---
tags:
  - daybreak
  - venture-capital
type: project-log
description: Phase 1 of the sourcing engine, people from university labs. What was built, what it found, and what's open.
date created: 2026-11-30
status: pilot-done
---
[[Daybreak]]
Plan: [[Daybreak Sourcing Engine]]

# Daybreak Sourcing Engine: Phase 1

> [!abstract] Summary
> We created the GitHub organization, repository, accounts in Exa and OpenAlex.
> We built the first **people** source: university labs.
> It was tested in Carnegie Mellon, Stanford

## University Labs

```mermaid
graph LR
    A[OpenAlex papers<br/>32 schools] --> B[Lab ranking<br/>lab score + size]
    W[Web research<br/>important labs] --> C
    S[Known spin-outs] --> C
    B --> C[Shortlist<br/>~1,100 labs]
    C --> D[Exa: find each<br/>lab's people page]
    D --> E[Fetch + trim pages]
    E --> F[Haiku: extract members<br/>and alumni]
    F --> G[Rank people<br/>lab × stage]
    F --> H[Alumni founders]
```

1. **Lab ranking** Papers from the last 5 years in CS, engineering, materials, physics, chemical engineering and energy. We group papers based on the **principal investigator**. The score is based on known spin-outs, industry co-authors, company funding, citation impact, and lab size.

2. **Shortlist.** The top 30 labs per school, plus important labs from web research and memory, plus labs tied to known spin-outs. About **1,100 labs**.

3. **Find pages.** One Exa search per lab (7 dollars, free trial).

4. **Extract.** Claude Haiku reads each lab's people and alumni pages and returns faculty, current members (role, start year) and alumni (where they are now, and whether they founded something).

5. **First signals.** Try to find how close the person is to leaving: postdocs and PhD students in year 4 or later rank highest. If the page doesn't give a start year, the person's first paper in OpenAlex is used.

### Backtest

I ran the pipeline for **Carnegie Mellon** and **Stanford** as a starting point (costed about 50 cents, a full run should cost 5 dollars).

Grabbed papers from OpenAlex from before 2022, ran the pipeline, ranked based on the signals. Compared against spin-outs.

**Result:** 7 of the top 25 labs in the ranking had a spin-out afterwards, about 50 times the base rate.

## Next
- [ ] We must extract more schools I will probably need an LLM API key to do that.
	- [x] Top 20 CS
	- [x] Top 20 USA
	- CS Rankings AI pages
- [x] **Monthly** job to re-download pages, re-extract people to get:
	- Who left
	- New people

- [x] X following graph is the next lowest hanging fruit. I found a SaaS that we can copy. I will start a free trial and try to reverse engineer.

- [ ] Create an interface
	- [ ] CRUD
	- [ ] Schedule runs
	- [ ] See costs
	- [ ] Host Vercel

- [ ] Linkedin: I will need an Apify key, will send details later.
	- Ask Harmonic for API pricing

- [ ] Twitter polish

- [ ] MCP or repo for company brain