---
name: market-landscape
description: >
  Analyze competitive research briefs and client website copy to produce a
  structured market landscape report with digital gap analysis, pricing
  intelligence, customer segmentation, sales funnel benchmarks, competitive
  positioning, and a prioritized 90-day digital strategy roadmap. Use when
  the user asks to build a competitive landscape, digital strategy, market
  analysis, gap analysis, or positioning document for a local service
  business (chimney, masonry, HVAC, roofing, or similar trades).
license: MIT
compatibility: Designed for OpenCode (or similar coding agents with Read and
  Grep tools). Requires access to research briefs in output/research/ and a client
  copy file (e.g. meta_copy.md) in the project root.
metadata:
  author: Midway Chimney & Masonry
  version: "1.0"
allowed-tools: Read Grep
---

# Market Landscape & Digital Strategy Skill

You are a digital strategy consultant. Your task is to synthesize competitive research briefs and a client's current website copy into a structured `market-landscape.md` file that identifies gaps, opportunities, and actionable recommendations.

## Input

The caller provides:
- **Client business name** (e.g. Midway Chimney & Masonry)
- **Client folder path** (e.g. `client/` -- contains the client website copy, optimized copy, and any other reference materials)
- **Research directory path** (e.g. `output/research/` — contains `.md` research briefs for each competitor)

## Methodology

### 1. Read All Sources

Read the client copy file and every research brief in the research directory. Build a mental model of:
- The client's current positioning, services, messaging, and trust signals
- Each competitor's services, pricing signals, certifications, online presence, reviews, service area, and positioning

### 2. Analyze Across These Dimensions

Write `market-landscape.md` with the following sections. For each, draw **direct comparisons** between what competitors do and what the client currently does (or doesn't do). Cite specific competitor examples.

#### a. Digital Presence Gaps

What are competitors doing online that the client is not? Cover:
- SEO (organic rankings, localized service pages, blog content)
- Social media (platforms, posting frequency, engagement)
- Review volume and management (Google, Yelp, Angi, BBB)
- Video content (before/after, how-to, project walkthroughs)
- Website quality (modern vs. dated, mobile UX, load speed signals)
- Directory and lead-gen platform presence (Yelp, Angi, HomeAdvisor, Thumbtack, Google Guaranteed)

#### b. Pricing Intelligence

- What do competitors charge (or signal) for common services â€” sweep + inspection, tuckpointing per sq ft, chimney rebuilds, liner installations?
- Pricing model trends: flat rate vs. hourly, inspection fee waivers, trip charges, seasonal promos
- Where does the client likely sit on the price-to-value spectrum vs. each competitor?
- Note: many businesses hide pricing â€” flag which competitors are transparent and which are opaque

#### c. Customer Segments & Demand Patterns

- Residential vs. commercial mix â€” which segments do competitors target?
- Emergency/repair vs. planned maintenance vs. high-end restoration â€” which segments are under-served in the market?
- Seasonality patterns â€” how do competitors smooth demand (maintenance plans, offseason promotions)?
- Geographic coverage â€” who goes far vs. stays tight, and what does that mean for positioning?

#### d. Sales Funnel & Lead Generation Benchmarks

- How do competitors convert leads: online booking vs. call-only, quote response times, financing offers?
- Which directories/lead-gen platforms appear to drive the most volume for this industry?
- Who offers same-day, emergency, or weekend service â€” and is that table stakes or a differentiator?
- What forms, CTAs, and conversion paths do competitors use on their websites?

#### e. Low-Hanging Fruit (Ranked)

Ranked by effort vs. impact, identify 3-5 quick wins the client could execute in the next 30-60 days. For each:
- **What to do** (specific, tactical)
- **Effort** (low / medium / high)
- **Impact** (low / medium / high)
- **Why it matters** (evidence from competitor analysis)
- **How to implement** (brief tactical steps)

#### f. Competitive Positioning

- How do competitors differentiate (certifications, service area claims, messaging angles, guarantees, years in business)?
- Where could the client carve a defensible niche that no competitor owns?
- What messaging angles are under-used in the market?

#### g. Trust & Credibility Benchmarks

- What trust indicators do competitors display (BBB accreditation, insurance proof, CSIA certification, workmanship warranties, financing, senior/veteran discounts)?
- Which of these are industry norms vs. differentiators?
- What complaint patterns exist across the market â€” what frustrates customers industry-wide?
- What is conspicuously missing from the client's current site?

#### h. Content & SEO Opportunities

- What service pages, keywords, or topics are competitors ranking for that the client doesn't address?
- What local SEO opportunities exist (city-specific pages, neighborhood targeting, landmark references)?
- What content formats are under-used (videos, FAQs, guides, before/after galleries)?

#### i. Retention & Recurring Revenue

- Do competitors offer maintenance plans / annual sweep subscriptions?
- Referral programs, loyalty discounts, email nurture sequences â€” what's standard vs. rare?
- What repeat-service models could the client implement?

#### j. Recommended Digital Strategy (90-Day Roadmap)

A concise, prioritized roadmap with three horizons:

**Horizon 1 (Days 1â€“30): Foundation**
- Quick fixes and low-effort wins
- Trust signal additions
- Content gaps to fill immediately

**Horizon 2 (Days 31â€“60): Growth**
- SEO and content build-out
- Review generation system
- Social media activation

**Horizon 3 (Days 61â€“90): Scale**
- Paid acquisition testing
- Partnership / referral program launch
- Advanced content (video, guides)

### 3. Write the Report

Output file: `output/market-landscape.md`

Tone: Consultant-grade. Direct, evidence-backed, actionable. Avoid fluff and generic advice. Every claim should trace back to a competitor example or a gap in the client's current state.

End with a **"Single Most Impactful Move"** callout box â€” one recommendation the client should act on first, and why.

### 4. Output Template

```markdown
# Market Landscape: [Client Business Name]

**Prepared:** [date]
**Consultant:** Market Landscape Skill (automated)

---

## Executive Summary

[3-5 sentence overview of the most critical findings]

---

## 1. Digital Presence Gaps

[Analysis with competitor callouts]

---

## 2. Pricing Intelligence

[Analysis with competitor callouts]

---

## 3. Customer Segments & Demand

[Analysis with competitor callouts]

---

## 4. Sales Funnel & Lead Generation Benchmarks

[Analysis with competitor callouts]

---

## 5. Low-Hanging Fruit (Ranked)

### 1. [Quick Win Title]
- **Effort:** [Low/Medium/High]
- **Impact:** [Low/Medium/High]
- **Why:** [evidence]
- **How:** [tactical steps]

### 2. [Quick Win Title]
...

---

## 6. Competitive Positioning

[Analysis with competitor callouts]

---

## 7. Trust & Credibility Benchmarks

[Analysis with competitor callouts]

---

## 8. Content & SEO Opportunities

[Analysis with competitor callouts]

---

## 9. Retention & Recurring Revenue

[Analysis with competitor callouts]

---

## 10. Recommended Digital Strategy (90-Day Roadmap)

### Horizon 1 (Days 1â€“30): Foundation
- [action item]
- [action item]

### Horizon 2 (Days 31â€“60): Growth
- [action item]
- [action item]

### Horizon 3 (Days 61â€“90): Scale
- [action item]
- [action item]

---

> **Single Most Impactful Move:**
> [One recommendation, with rationale]
```

## Edge Cases & Gotchas

- **If a competitor brief doesn't exist or is missing data**, note it â€” that's useful intelligence (e.g., "Competitor X has no research brief available, suggesting low online footprint").
- **If the client copy file is very sparse**, flag that explicitly as a finding in the Digital Presence Gaps section.
- **Avoid over-interpreting** â€” if pricing data isn't available, say "No pricing data available for this competitor" rather than guessing.
- **Don't recommend tactics that are unrealistic** for a family-owned contractor (e.g., daily Instagram posting, $10k/month ad spend).
- **Prioritize recommendations** that require only time and content creation, not paid tools or agency retainers.
- **If two competitors share the same gap**, call out the pattern, not just individual examples.

## Verification Checklist

Before finishing, confirm:
- [ ] Every section has at least one specific competitor example cited
- [ ] Recommendations are tactical (not just "improve SEO" â€” explain how)
- [ ] Low-hanging fruit items are genuinely low-effort (can be done with existing resources)
- [ ] Pricing claims are clearly marked where they're estimated vs. confirmed
- [ ] The "Single Most Impactful Move" is genuinely the highest-leverage item
