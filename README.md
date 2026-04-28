# Market Gap Finder

**An agent skill that discovers underserved niches and untapped opportunities in any market.** Mines customer complaints, competitor blind spots, emerging trends, and geographic gaps to surface specific business opportunities most people miss.

## What It Does

Give it any industry and it delivers:

- **Industry overview** — market size, major players, customer segments
- **4-6 scored gaps** — each with evidence, target customer, business model, and feasibility assessment
- **Gap ranking** — prioritised by demand evidence, competition vacuum, revenue potential, accessibility, and timing
- **The #1 opportunity** — deep dive on the strongest gap with a 30-day action plan
- **Trend analysis** — macro forces creating new gaps right now

## The Three-Skill Pipeline

This skill pairs with two companion skills for a complete business discovery workflow:

1. **Market Gap Finder** (this skill) → Find the opportunity
2. **[Side Hustle Evaluator](https://github.com/mloki23/side-hustle-evaluator)** → Stress-test whether it's viable
3. **[Competitor Intel Briefer](https://github.com/mloki23/competitor-intel-briefer)** → Scope the competitive landscape

## Installation

### Claude Code
```bash
cp -r market-gap-finder ~/.claude/skills/
```

### Hermes Agent
```bash
cp -r market-gap-finder ~/.hermes/skills/
```

### GitHub Copilot
```bash
cp -r market-gap-finder .github/skills/
```

### OpenAI Codex
```bash
cp -r market-gap-finder .codex/skills/
```

## Usage

Just ask your agent:

- "Find market gaps in the Australian home renovation industry"
- "What niches are underserved in online fitness coaching?"
- "Where's the opportunity in pet tech?"
- "I want to start a business — find me gaps in the meal prep delivery space"
- "What's missing in the accounting software market for freelancers?"

The skill activates automatically when it detects a market gap or niche discovery request.

## Scoring System

Each gap is scored across 5 dimensions (1-10):

| Dimension | What It Measures |
|-----------|-----------------|
| Demand Evidence | How strong is proof that people want this? |
| Competition Vacuum | How empty is the space? |
| Revenue Potential | How much money is here? |
| Accessibility | How easy is it to enter? |
| Timing | Is the window open right now? |

## Requirements

- An agent that supports the SKILL.md standard
- Web search capability (built into most agents)
- No API keys or paid services needed

## License

MIT — use it however you want.

## Author

Built by [@mloki23](https://github.com/mloki23)
