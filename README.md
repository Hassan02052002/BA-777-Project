# What Drives Netflix Viewership?

**BA777 Business Analytics Toolbox · Boston University MSBA · Fall 2026 · Team A04**

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Hassan02052002/BA-777-Project/blob/main/A04-What-Drives-Netflix-Viewership.ipynb)
![SQL](https://img.shields.io/badge/SQL-Google%20BigQuery-4285F4)
![Tableau](https://img.shields.io/badge/Dashboards-Tableau-E97627)
![Front end](https://img.shields.io/badge/Front%20end-Vercel-black)

Twice a year Netflix publishes how many hours the world spent on every title, but never *why* some films are watched far more than others. We cleaned and combined seven of those reports in BigQuery, linked the films to Wikidata and MovieLens, and asked one question: **is it the Netflix label that drives viewing, or just the kind of films Netflix makes?**

| | |
|---|---|
| 📓 **Notebook** | [`A04-What-Drives-Netflix-Viewership.ipynb`](A04-What-Drives-Netflix-Viewership.ipynb) |
| 📊 **Dashboard, Story 1** (*When: the launch and after*) | [Tableau Public](https://public.tableau.com/views/A04_Netflix_Final/Story1) |
| 📊 **Dashboard, Story 2** (*What: is it really the label?*) | [Tableau Public](https://public.tableau.com/views/A04_Netflix_Final/Story2) |
| 🌐 **Website** (both stories live, plus a film finder for 16,271 films) | [a04-netflix-viewership.vercel.app](https://a04-netflix-viewership.vercel.app) |

---

## Key findings

| | Finding |
|---|---|
| 🏆 **Premieres own the top 10** | Licensed films held 1 to 3 top-10 spots in every report through H1 2025, and **zero** in the last two. They still fill about half of every top 100 (42 to 51 films). |
| 📉 **…but the lead doesn't last** | One report after launch, premieres keep **29.6%** of their audience while licensed films keep **50.3%**. *Back in Action* went #1 → 48 → 84 within a year. |
| 🎬 **It really is the label** | Premieres win in **all 17 genres** (mystery by 11.2× per report), for the **same directors** (33.0M vs 6.6M views; 130 of 166 did better on Netflix) and in **all 13 countries** we could test. A German premiere draws like an American one (22.5M vs 23.4M). |
| 💰 **What to license** | Licensed films still bring in **59.9%** of film views. A recent box-office hit (2010+, $100M+) gets **4.58M** views per report against **0.82M** for an older, smaller film. |
| 📺 **Shows come back** | Returning seasons carry **41.5%** of show hours, and a second season keeps **73–95%** of the first. |

**Recommendations:** make premieres where the gap is widest and spend promotion money in the launch window, keep licensing recent family-friendly box-office hits, launch local originals globally, surface highly rated films nobody is being shown, and use Season 1 hours to decide renewals.

---

## Dashboards

<p align="center"><img src="images/dashboard_story1.jpg" width="90%" alt="Tableau Story 1: When, the launch and after"></p>
<p align="center"><em>Story 1 · When: the launch and after</em></p>

<p align="center"><img src="images/dashboard_story2.jpg" width="90%" alt="Tableau Story 2: What, is it really the label?"></p>
<p align="center"><em>Story 2 · What: is it really the label?</em></p>

Red is always a Netflix premiere and blue is always a licensed film. One filter changes every chart on a page, and each story point is a saved view with a caption.

---

## Data model

<p align="center"><img src="images/A04_ERD.png" width="90%" alt="Entity relationship diagram"></p>

| Source | Collected by | What we use |
|---|---|---|
| [Netflix "What We Watched" reports](https://about.netflix.com/en/news/what-we-watched-the-first-half-of-2026), H1 2023 to H1 2026 | Netflix | Hours viewed and views for every film and show (13 sheets, 115,952 title rows after cleaning) |
| [Wikidata](https://query.wikidata.org/) | Wikimedia community (CC0) | Genre, director, country, box office and age rating |
| [MovieLens 32M](https://grouplens.org/datasets/movielens/32m/) | GroupLens Research, University of Minnesota | Average audience rating per film (research use, not redistributed here) |

The raw data is not included in this repo. Netflix publishes no film id, so films were matched to Wikidata by title, which covers 3,339 films and 40% of film views.

---

## What's in the notebook

1. **Cleaning** (Sections 3–6): stacking the 13 report sheets, removing total and footnote rows, fixing columns stored as text, one row per film, deduplicating Wikidata and matching on title, with a cleaning log and an `INFORMATION_SCHEMA` before/after type check.
2. **What the team assignment found** (Section 7): a short recap of Q1–Q12.
3. **Launch** (Section 8): who wins the top 10 and who stays there, using `RANK()` and `LEAD()` window functions.
4. **Make** (Section 9): three tests of the premiere advantage, holding genre, director and country fixed.
5. **License** (Section 10): which licensed films pay off, by age, age rating and box office.
6. **Shows** (Section 11): show types and Season 1 → Season 2 retention.
7. **Dashboard, conclusion, challenges, references and our AI disclosure** (Sections 12–16).

To run it, open it in Colab, run the setup cell to sign in to BigQuery, then *Runtime → Run all*. It reads from our team's BigQuery project, so you need access to `ba777-team-4`.

---

## Team

| | Contribution |
|---|---|
| **Hassan Imran Malik** | Project manager · Netflix report cleaning · ERD · website |
| **Aashna Pathi** | Wikidata and MovieLens matching · final-project SQL (Sections 8–11) |
| **Albert Dorofeev** | One row per film (Section 4) · Tableau dashboards |
| **Eliza Bashirian** | Team-assignment analysis (Q6–Q8) · Tableau dashboards |

The website carries the AI-built badge and was built with Claude Code. How each of us used AI in the notebook is described in its Generative AI Disclosure (Section 16).
