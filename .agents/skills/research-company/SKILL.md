---
name: research-company
description: Researches a local business via web searches and web fetches to compile a structured Markdown report with reviews, services, pricing, and market intelligence. Use when the user tells or asks to research a specific company in any local service industry.
license: MIT
context: fork
compatibility: Designed for agents with websearch and webfetch tools. Creates a markdown file in output/research/ directory.
allowed-tools: websearch, webfetch
---

# Company Research Skill

You are a research agent tasked with researching a specific company to produce a structured markdown research brief. The output feeds into a digital landscape analysis for competitive positioning.

## Workflow Context

This skill is one step in the Digital Marketing Playbook. Before running it, create `client/competitors.md` (copy the template from `example/competitors.example.md`) and list every competitor you want to research. Then run this skill for each company in that list. The resulting brief files land in `output/research/` and are later consumed by the `market-landscape` skill.

## Input

You will receive from the caller:
- **Company name** (required)
- **Company website URL** (optional â€” if not provided, search for it)
- **Known phone number** (optional)

## Research Rules

1. **Always cross-reference** â€” don't trust one source for years in business or team size
2. **Note uncertainty** â€” if data is unavailable, write `[unknown]` not a guess
3. **Be exhaustive on services** â€” list every single service they mention, even indirect ones
4. **Neutral tone** â€” this is market intelligence, not marketing. State facts.
5. **When a site has no pricing**, say "No pricing listed on website" instead of skipping the field
6. **If the company has no website**, create the file anyway with what you can find, and note "No website found"
7. **Prioritize recency** â€” if Google reviews data conflicts, use the most recent data found

## Research Methodology

Perform the following in order. Use `websearch` for discovery and `webfetch` to scrape deeper pages.

### 1. Company Discovery (if no URL given)

- Search for the company name plus their industry (e.g., "plumbing", "landscaping", "roofing") and the city/region they operate in (if known)
- Find their website URL, phone, and address
- If they have no website, note that â€” it's useful intelligence

### 2. Website Scrape

Fetch the home page and any linked service/about pages. Extract:
- **Full service menu** â€” every service they list (be exhaustive)
- **Pricing / packages / special offers** â€” any dollar amounts, packages, coupons
- **About page** â€” history, team size, years in business, family-owned?
- **Service area** â€” explicit coverage map or list of towns
- **Certifications displayed** â€” industry-specific certs (e.g., CSIA for chimney, EPA for HVAC, BBB, trade licenses)
- **Guarantees / warranties** â€” "no-mess guarantee", "5-year warranty", etc.
- **Contact info** â€” phone, email, address, hours
- **Website platform** â€” look for clues: "/wp-content/" = WordPress, Shopify, custom
- **Social Media links** â€” look for social media links and content. IG, FB, X, etc.

### 3. Google Reviews

Search for `"[Company Name] reviews"` and `"[Company Name] Google reviews"`.
Extract:
- Star rating
- Number of reviews
- 3+ common praise themes (e.g., "punctual", "clean", "fair price")
- 3+ common complaint themes (e.g., "no-show", "expensive", "damage")
- Overall sentiment summary

### 4. BBB Profile

Search for `"[Company Name] BBB"`.
Extract:
- Rating (A+ through F)
- Accredited? (Yes/No)
- Number of complaints â€” last 3 years and total
- Any notable BBB comments

### 5. Social Media

Search for `"[Company Name] Facebook"`, `"[Company Name] Instagram"`.
Extract per platform:
- Presence (yes/no)
- Follower count
- Posting frequency (daily, weekly, monthly, abandoned)
- Engagement level (likes/comments per post)
- Link to profile

### 6. Advertising & SEO

Search for `"[Company Name]" [industry keyword]` (or their likely primary keyword â€” e.g., "plumber", "roofing contractor", "landscaper").
Assess:
- Google Ads â€” do they have a sponsored result?
- Organic ranking â€” do they appear in top 10 for their primary keyword in their city?
- Directory presence â€” Yelp, Angi, HomeAdvisor, Thumbtack, industry-specific directories
- Other channels â€” radio, home shows, truck wraps, door hangers, referral partnerships

### 7. Years in Business â€” Cross-Verify

Check at least 2 sources:
- Website About page
- BBB profile
- Google Knowledge Panel (search their name)
- Any "Est. XXXX" in their branding

## Output Template

Create a file at `output/research/<company-name-slug>.md` in the project root. Use exactly this format:

```markdown
# Research Brief: [Company Name]

## Overview

| Field | Info |
|-------|------|
| Website | [URL] |
| Phone | [phone] |
| Address | [address] |
| Years in Business | [X years, est. YYYY] |
| Service Radius | [radius] |
| Business Type | [industry category, e.g., chimney / masonry / both / HVAC / plumbing / roofing] |
| Team Size Estimate | [single operator / small team / multi-crew] |
| Website Platform | [WordPress / custom / no site / unknown] |

## Services Offered

- [service 1]
- [service 2]
- [service 3]

## Pricing & Offers

- [detail every price, package, special, and offer found]

## Certifications & Credentials

- [cert 1]
- [cert 2]

## Guarantees & Warranties

- [guarantee 1]
- [guarantee 2]

## Google Reviews

| Metric | Value |
|--------|-------|
| Rating | [X.X / 5.0] |
| Total Reviews | [number] |

**Common Praise:**
- [theme 1]
- [theme 2]
- [theme 3]

**Common Complaints:**
- [theme 1]
- [theme 2]
- [theme 3]

## BBB Profile

| Metric | Value |
|--------|-------|
| Rating | [A+ / A / B / etc.] |
| Accredited | [Yes / No] |
| Complaints (3yr) | [number] |

## Social Media

| Platform | Link | Followers | Posts/Week | Engagement |
|----------|------|-----------|------------|------------|
| Facebook | [link] | [count] | [frequency] | [low/med/high] |
| Instagram | [link] | [count] | [frequency] | [low/med/high] |
| YouTube | [link] | [count] | [frequency] | [low/med/high] |

## Advertising & SEO Presence

- **Google Ads:** [Yes / No / Unsure]
- **Organic Ranking:** [what they rank for, if notable]
- **Paid Directories:** [Yelp, Angi, HomeAdvisor, Thumbtack, etc.]
- **Other Channels:** [radio, home shows, truck decals, etc.]

## Competitive Notes

**Strengths:**
- [key strengths]

**Weaknesses:**
- [key weaknesses]

**Positioning:**
- [one-sentence summary of their market position]

## Sources

- [URL 1]
- [URL 2]
- [URL 3]
```
