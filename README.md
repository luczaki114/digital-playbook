# Digital Marketing Playbook

A reusable digital strategy framework for local service businesses, built and validated against a real Chicago chimney + masonry contractor (Midway Chimney & Masonry).

## Repository Map

\\\
.agents/skills/           COMMITTED — Portable, reusable skills (the "playbook")
  ├── market-landscape/   Synthesizes research briefs → market landscape report
  └── research-company/   Researches a single competitor → structured brief

output/                   GITIGNORED — Generated analysis deliverables
  ├── market-landscape.md       Full competitive intelligence report (v1)
  ├── market-landscape-v2.md    Skill-generated v2 with 90-day roadmap
  ├── market-synthesis-plan.md  Methodology used for the synthesis
  ├── phases-and-pricing.md     Compact rebuild plan + pricing strategy
  ├── website-rebuild-plan.md   Phased website rebuild plan
  └── SESSION-SUMMARY.md        Session notes for resuming work

research/                 GITIGNORED — Raw competitor research briefs

client/                   GITIGNORED — Client confidential materials
  ├── meta_copy.md              Extracted website copy
  ├── optimized-copy.md         Lead-gen optimized copy
  └── .webflow-prompt           Webflow build prompt

.playwright-mcp/          GITIGNORED — Playwright automation artifacts

.gitignore
README.md                 ← You are here
\\\

## How the Playbook Works

1. **Research** — Use \esearch-company\ skill to research a competitor, producing a brief in \esearch/\
2. **Synthesize** — Use \market-landscape\ skill to analyze all briefs + client copy, producing a report in \output/\
3. **Strategize** — Use the output report to inform website rebuild, pricing, positioning, and content plan

Each skill accepts parameters (client copy path, research directory path) so they work for any local service business — chimney, HVAC, roofing, masonry, plumbing, etc.
