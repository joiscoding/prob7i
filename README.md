# Probably a 7 Iron

> Benchmarking LLMs as golf caddies - which AI gives the best advice on the course?

## What is this?

A golf simulation system that tests how well different Large Language Models perform as caddies. The simulation includes:

- **Realistic course layouts** - Terrain features (fairway, rough, bunkers, water, greens)
- **Player simulation** - Handicap-based shot variance using real-world statistics
- **LLM Caddie** - AI recommends club selection and target positioning
- **Score tracking** - Run multiple games and compare average scores

## Quick Start

```bash
# Install dependencies
npm install

# Set up API keys
cp .env.example .env
# Edit .env with your OpenAI/Anthropic/Google API keys

# Run a simulation
npx ts-node src/index.ts \
  --course pebble-beach \
  --hole 1 \
  --handicap 30 \
  --caddie gpt \
  --games 10
```

## Usage

```bash
# Basic usage
npx ts-node src/index.ts --handicap 20 --caddie gpt --games 5

# Options
--course      Course name (default: pebble-beach)
--hole        Hole number (default: 1)
--handicap    Player handicap: 0, 10, 20, or 30
--caddie      LLM provider: gpt, claude, or gemini
--games       Number of games to simulate
--viz         Visualization: none, final, or all
```

## Configuration

Create a `.env` file with your API keys:

```
OPENAI_API_KEY=sk-...
ANTHROPIC_API_KEY=sk-ant-...
GOOGLE_AI_API_KEY=...
```

## Architecture

See [docs/architecture.md](docs/architecture.md) for detailed system design, data structures, and simulation models.

## License

MIT
