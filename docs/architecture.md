# Architecture

High-level design overview for the golf caddie simulation system.

## System Overview

```mermaid
flowchart LR
    subgraph core [Core Modules]
        Map[MapSim]
        Player[PlayerSim]
        Caddie[LLMCaddie]
    end
    
    Gameplay[Gameplay Engine]
    Score[Score Calculator]
    Viz[Visualization]
    
    Map --> Gameplay
    Player --> Gameplay
    Caddie --> Gameplay
    Gameplay --> Score
    Gameplay --> Viz
```

## Game Loop

```mermaid
sequenceDiagram
    participant G as Gameplay
    participant M as MapSim
    participant C as LLMCaddie
    participant P as PlayerSim
    
    loop Until holed out
        G->>M: Get ball position & terrain
        G->>C: Request advice
        C-->>G: Club + target recommendation
        G->>P: Execute shot
        P-->>G: Landing position
        G->>M: Update ball position
        G->>G: Check penalties / holed out
    end
```

## Coordinate System

```
         Y (yards toward pin)
         ↑
    400  │  ● Pin
         │ ○ Green
    300  │ │
         │ │ Fairway
    200  │ │
         │ ⬬ Bunker
    100  │ │
         │ │
      0  │ ◎ Tee
         └──────────────→ X (lateral)
        -50    0    50

Origin: Tee = (0, 0)
Y-axis: Distance along hole (toward pin)
X-axis: Lateral (+right, -left when facing pin)
Units: Yards
```

## Data Structures

### Point
| Field | Type | Description |
|-------|------|-------------|
| x | number | Lateral position (yards) |
| y | number | Distance along hole (yards) |

### TerrainType
`tee` | `fairway` | `rough` | `sand` | `water` | `green` | `out_of_bounds`

### HoleConfig
| Field | Type | Description |
|-------|------|-------------|
| name | string | e.g., "Pebble Beach Hole 1" |
| par | number | Par for the hole |
| tee | Point | Starting position (0, 0) |
| pin | Point | Hole location |
| features | TerrainFeature[] | Terrain polygons |

### ClubType
`driver` | `wood3` | `wood5` | `iron4-9` | `pw` | `gw` | `sw` | `lw` | `putter`

### Handicap
`0` | `10` | `20` | `30`

### GameState
| Field | Type | Description |
|-------|------|-------------|
| ball | BallPosition | Current ball location + terrain |
| hole | HoleConfig | Hole being played |
| player | PlayerConfig | Handicap and stats |
| shotHistory | ShotRecord[] | All shots this hole |

### CaddieAdvice
| Field | Type | Description |
|-------|------|-------------|
| club | ClubType | Recommended club |
| target | Point | Where to aim |
| reasoning | string | Explanation |

## Club Distances (yards)

| Club | 0 HCP | 10 HCP | 20 HCP | 30 HCP |
|------|-------|--------|--------|--------|
| Driver | 285 | 250 | 215 | 185 |
| 3-Wood | 250 | 225 | 195 | 165 |
| 5-Wood | 235 | 210 | 180 | 150 |
| 4-Iron | 200 | 175 | 150 | 125 |
| 5-Iron | 185 | 165 | 140 | 115 |
| 6-Iron | 175 | 155 | 130 | 108 |
| 7-Iron | 165 | 145 | 125 | 100 |
| 8-Iron | 150 | 135 | 115 | 92 |
| 9-Iron | 140 | 125 | 105 | 85 |
| PW | 130 | 115 | 95 | 78 |
| GW | 115 | 100 | 82 | 65 |
| SW | 100 | 85 | 68 | 52 |
| LW | 85 | 70 | 55 | 40 |

## Dispersion Model

Shots land in a circular area around the target using **Gaussian distribution**:

```
        95% of shots within radius
                 ↓
           ●●●●●●●●●●●
         ●●●●●●●●●●●●●●●
        ●●●●●●●●●●●●●●●●●
       ●●●●●●●●●◎●●●●●●●●●  ← Target
        ●●●●●●●●●●●●●●●●●
         ●●●●●●●●●●●●●●●
           ●●●●●●●●●●●

         |← radius →|
```

### Dispersion Radius (yards)

| Club | 0 HCP | 10 HCP | 20 HCP | 30 HCP |
|------|-------|--------|--------|--------|
| Driver | 15 | 20 | 27 | 37 |
| 7-Iron | 6 | 9 | 14 | 20 |
| PW | 3 | 5 | 8 | 13 |
| LW | 2 | 4 | 6 | 9 |

## Terrain Effects

| Terrain | Distance | Dispersion |
|---------|----------|------------|
| Tee | 100% | 100% |
| Fairway | 100% | 100% |
| Rough | 92% | 130% |
| Sand | 80% | 150% |

### Penalties
- **Water**: 1 stroke, drop near entry point
- **Out of Bounds**: 1 stroke, re-hit from previous position

## Putting

Make percentage by distance from pin:

| Distance | 0 HCP | 10 HCP | 20 HCP | 30 HCP |
|----------|-------|--------|--------|--------|
| 0-3 ft | 98% | 96% | 90% | 82% |
| 3-6 ft | 75% | 65% | 55% | 40% |
| 6-9 ft | 48% | 39% | 33% | 24% |
| 9-12 ft | 34% | 26% | 18% | 12% |
| 12-18 ft | 19% | 18% | 14% | 9% |
| 18+ ft | <12% | <10% | <7% | <4% |

If putt misses, ball ends up at **30-55%** of original distance (varies by handicap).

## Holed Out Condition

Ball is holed when:
1. Putt succeeds (random roll vs make percentage), OR
2. Any shot lands within ~1 foot of pin (chip-in / hole-in-one)
