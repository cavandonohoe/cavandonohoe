
# Cavan Donohoe

[![Website](https://img.shields.io/badge/site-cavandonohoe.github.io-1f6feb?logo=github)](https://cavandonohoe.github.io/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-cavan--donohoe-0a66c2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/cavan-donohoe/)
[![Email](https://img.shields.io/badge/email-cavandonohoe%40gmail.com-informational?logo=gmail&logoColor=white)](mailto:cavandonohoe@gmail.com)
[![Open to help & freelance R/stats
work](https://img.shields.io/badge/open%20to-help%20%26%20freelance%20R%2Fstats%20work-2ea44f)](#work-with-me)

## About me

I’m a data scientist and statistical programmer. I’ve been writing R
day-to-day since 2019, mostly building R packages, data
pipelines, and validated reporting for clinical research.
Reproducibility, code review, and audit-readiness are the baseline for
everything I ship.

Alongside the data-science work, I’ve leaned hard into the software
engineering side of the craft: package design, testing, CI/CD,
deployment, and the tooling that keeps an analytics codebase honest as
it grows. I’m always up for interesting problems on both halves, whether
that’s a full-time role, a freelance project, or just helping someone
get unstuck (see [Work with me](#work-with-me)).

## Work with me

I keep some cycles free for R / data / stats work outside my day job,
and I like helping people get unstuck. If any of these sound like you,
reach out:

- **Stuck on something in R?** Gnarly `dplyr`/`tidyr` reshapes, a `gt`
  table that won’t format, a `ggplot2` figure you need
  publication-ready, a Shiny app misbehaving, a reproducibility or
  `renv` headache. Happy to take a quick look, no strings attached.
- **Need a small, well-built thing?** A dashboard, a reproducible
  report, a data pipeline, or a one-off analysis, done properly, with
  tests and documentation. Open to freelance / contract projects that
  are a good fit.
- **Learning R or leveling up?** I enjoy mentoring newer analysts and
  statistical programmers on packages, testing, and clean, review-ready
  code.

The clinical work I do professionally stays private, but the craft
(validated, reproducible, audit-ready code) is exactly what I bring to
anything I take on. The fastest way to reach me is
[LinkedIn](https://www.linkedin.com/in/cavan-donohoe/) or
[email](mailto:cavandonohoe@gmail.com).

## Featured projects

| Project | What it is | Stack |
|----|----|----|
| [**cavandonohoe.github.io**](https://github.com/cavandonohoe/cavandonohoe.github.io) | Personal site built from R Markdown, rebuilt by GitHub Actions on every push. Scheduled workflows refresh datasets from public sources (Zillow, IMDb, S&P 500, box-office); lint, typo, link, accessibility, and Lighthouse checks run on every PR. Also hosts a seven-lesson Learn R course and an SDTM-with-R walkthrough. | R Markdown · GitHub Pages · GitHub Actions |
| [**rent-vs-buy**](https://github.com/cavandonohoe/rent-vs-buy) | Interactive Shiny app comparing buying vs. renting + investing, with amortization, breakeven sweeps, and equity over time. Deployed to Posit Connect Cloud with R tests in CI. | R · Shiny · plotly |
| [**confederate_statues**](https://github.com/cavandonohoe/confederate_statues) | Web-scraping pipeline that builds a dated timeline of Confederate-monument installations from Wikipedia, plus a small REST API that serves the cleaned dataset. | R · `rvest` · `ggplot2` · Python · FastAPI · Postgres |

## Commit SHA mosaic

Every square is one commit I've made to any of my public repos. A
commit's SHA is a hex string, and its first six characters happen to be
a valid color, so each commit gets painted its own color. Years run
newest first, so the size of each block shows how much I committed that
year. Bot commits and automated deploys are left out. A
[daily workflow](https://github.com/cavandonohoe/cavandonohoe.github.io/blob/main/.github/workflows/commit-mosaic.yml)
in the website repo redraws it.

<img src="https://raw.githubusercontent.com/cavandonohoe/cavandonohoe.github.io/main/images/readme/commit-mosaic.svg" alt="Commit SHA mosaic: one square per commit across my public repos, colored by the first six hex characters of its SHA and grouped by year." />

## How I work

The clinical reporting work I do professionally is private (regulated
data), but the patterns transfer:

- **Validated, audit-ready analyses.** Independent coding against
  production outputs is a normal part of my workflow. I’m used to
  writing code that someone else verifies line-by-line.
- **Tables, figures, and listings at scale.** Automated TFL pipelines
  using `gt` and `ggplot2`, parameterized so the same code produces
  outputs for different analysis sets, populations, and timepoints.
- **Statistical methods.** Survival, weighted analyses, proportions with
  Wilson, modified Wilson, Clopper-Pearson, and Simel CIs, plus
  sensitivity and specificity for diagnostic tests.
- **Package design.** Exported functions have roxygen docs and examples;
  edge cases have `testthat` tests; releases are reproducible with
  `renv`; breaking changes go through code review and changelogs.
- **CI/CD.** Every public repo I own runs CI. The [website
  repo](https://github.com/cavandonohoe/cavandonohoe.github.io/tree/main/.github/workflows)
  is the clearest example: 50+ GitHub Actions workflows covering
  `lintr`, typo checks, link checks, accessibility (`pa11y`),
  Lighthouse, Dependabot, scheduled data refreshes, and pages deploys.
- **Reproducibility.** Pinned dependency versions, deterministic builds,
  documented inputs and outputs. If a chart is on my site, the code and
  the data refresh that produced it are in the repo.
- **Beyond R.** Side projects in Python (a RAG document-chat app on
  FastAPI + pgvector, microdata reconstructions), TypeScript / Next.js /
  Supabase (pairwise rankers, scheduling apps), and multi-agent LLM
  experiments, like an agent research desk scored on a [live
  scoreboard](https://cavandonohoe.github.io/rental_desk.html)
  ([write-up](https://cavandonohoe.github.io/agent_experiments.html)).
  Most are private; happy to walk through code.

## Tech stack

**Languages.** R · SQL · Python · TypeScript · Bash

**R ecosystem.** tidyverse · `gt` · `ggplot2` · `shiny` · `roxygen2` ·
`testthat` · `pkgdown` · `renv` · `rmarkdown` / Quarto

**Data & cloud.** PostgreSQL / pgvector · AWS S3 · Supabase · Posit
Connect / Connect Cloud · Vercel · GitHub Pages

**Tooling.** Git / GitHub · GitHub Actions · GitLab CI · Docker ·
FastAPI · pre-commit · `lintr`
