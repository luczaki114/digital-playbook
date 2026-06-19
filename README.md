# Digital Playbook

A reusable digital strategy framework for local service businesses.

## How it works

1. **Define** — Drop the client'sreference docs into `client/` and build a competitor list in `client/competitors.md`.
2. **Research** — Use the `research-company` skill to research each competitor. Briefs land in `output/research/`.
3. **Synthesize** — Use the `market-landscape` skill to analyze all briefs alongside the client's references. The report goes to `output/market-landscape.md`.

## Skills

Two skills drive the workflow:

- **research-company** — Fetches web data (reviews, services, pricing) for a competitor and writes a structured brief.
- **market-landscape** — Combines client copy and all competitor briefs into a full competitive analysis with gap analysis, pricing intelligence, and a 90-day roadmap.

See `.agents/skills/` for details.
