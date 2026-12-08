# Power BI Dataviz World Championships 2027

My entries for the **Power BI Dataviz World Championships 2027**, the road to the live finale at **FabCon Atlanta (March 2027)**.
Each round is a new data challenge: build a Power BI report, tell a clear story and make it accessible.

| Round | Challenge | My report | Status |
|---|---|---|---|
| **1** | 🏨 **Pillow & Key Group** – pick a hotel brand and build a five-year investment strategy | [Goodnight Inn – Full rooms, fading loyalty](#round-1--goodnight-inn-full-rooms-fading-loyalty) | ✅ [Submitted](https://community.fabric.microsoft.com/discussions/pbi_contestsgallery/goodnight-inn--full-rooms-fading-loyalty-a-41m-plan-to-win-guests-back/5423007) |
| **2** | 🪐 **Find Us a Second Earth** – explain the exoplanet census and shortlist where a telescope should look first | [Second Earth](#round-2--find-us-a-second-earth) | ✅ [Submitted](https://community.fabric.microsoft.com/discussions/pbi_contestsgallery/find-us-a-second-earth/5460877) |

---

## Round 1 – Goodnight Inn: *Full rooms, fading loyalty*

**A $41M plan to win guests back.**

![Round 1 cover](round-1-goodnight-inn/cover.png)

🔗 **[View the submission](https://community.fabric.microsoft.com/discussions/pbi_contestsgallery/goodnight-inn--full-rooms-fading-loyalty-a-41m-plan-to-win-guests-back/5423007)**

### The challenge
Pillow & Key Group is a fictional hotel company with 165 hotels and four brands. The Board needs a five-year investment plan, but the budget cannot fund every project. This report reviews **Goodnight Inn** (budget & economy, 50 hotels, $60M budget).

### Page 1 – Brand Review
![Brand Review](round-1-goodnight-inn/Brand.png)

- **Rooms fill up, guests like us less.** Occupancy rose from 66.9% to 79.4% since 2021, while NPS fell from 8.5 to 3.3.
- **OTAs overtook direct bookings in 2023.** They now bring 50% of room revenue, and the shift cost **$4.8M in extra fees in 2025 alone**.
- **The older the room, the lower the NPS.** Hotels last refreshed 10+ years ago score NPS −4.4, vs +7.2 for those refreshed in the last 5 years.
- **Check-in and room complaints are rising fastest:** +25% and +17% per 1,000 room nights since 2021.

### Page 2 – Investment Strategy
![Investment Strategy](round-1-goodnight-inn/Investment.png)

- **Fund 7 initiatives for $41.1M and hold $19.0M in reserve.** Digital projects pay back fastest; airport extensions add capacity where demand overflows.
- **Not funded:** the room refresh, a new Boston hotel and the Kingston extension each take over 12 years to pay back, vs 5.2 years for the funded plan.
- **Impact:** +$7.9M operating profit per year from 2032; the plan recovers its full cost during 2034. A Low / Expected / High switch shows the range.

### Highlights
| Feature | What it does |
|---|---|
| Scenario switch | Low / Expected / High – every investment figure recalculates |
| Data-driven SVG panels | The recommendation banner and "Not funded, and why" panel redraw with the scenario |
| Monthly cash-flow model in DAX | Capex phasing, rooms out of service, 50/85/100% ramp-up, 8% discount rate, project dependencies |
| Hotel tooltip | Hover any hotel on the scatter for its name, city, age and KPIs |
| ⓘ How we calculated | A bookmark overlay with every assumption |
| Accessibility | WCAG-checked contrast, colour-blind-safe palette, alt text, tab order |

---

## Round 2 – Find Us a Second Earth

🪐 **21 of 6,470 planets are worth the telescope's time.**

![Round 2 – both pages](round-2-second-earth/assets/SecondEarth_pages.png)

🔗 **[View the submission](https://community.fabric.microsoft.com/discussions/pbi_contestsgallery/find-us-a-second-earth/5460877)**

### The challenge
Lead analyst for a fictional panel choosing where a future flagship space telescope should look first, using real data from the **NASA Exoplanet Archive** (frozen November 15, 2026).

- **Page 1 – The Census:** what's out there, and how did we find it? Built for a curious public audience.
- **Page 2 – The Shortlist:** where should the telescope look first, and why? Built for the Board.

### Page 1 – The Census
![The Census](round-2-second-earth/assets/Census.png)

- **6,470 confirmed planets around 4,862 stars** since the first in 1992.
- **The transit method dominates:** 74.2% of all planets (4,799) were found by watching a star dim.
- **Discovery peaked in 2016** with 1,504 new planets, 95% of them by transit.
- **A sky map** places every host star by position; 17 of them host an Earth-like candidate.

### Page 2 – The Shortlist
![The Shortlist](round-2-second-earth/assets/shortlist.png)

- **Only 21 of 6,470 planets are Earth-like candidates** — about 1 in 308. TOI-700 d ranks first.
- **Honest about certainty:** 9 of the 21 have a size that was *estimated, not measured* — shown as a measured range, not hidden.
- **Disputed planets are kept but ranked last** instead of being silently dropped.
- **637 planets (10%)** can't be placed in or out of the habitable zone because key data is missing — left off the shortlist, not ruled out.

### What counts as "Earth-like"?
A confirmed planet that is **both** in its star's **habitable zone** and **rocky in size** (radius between **0.5 and 1.6 × Earth's**).

### Highlights
| Feature | What it does |
|---|---|
| Definition funnel | Narrows 6,470 planets → 188 in the zone → 21 rocky → 18 undisputed |
| Certainty chart | Whiskers show each size's measured range; estimated sizes flagged; dashed lines mark Earth (1.0) and the rocky limit (1.6) |
| Measure-driven narrative | Every number in the text comes from a DAX measure — nothing is typed by hand |
| Ranking model | Earth Similarity first, confidence as tie-breaker, disputed planets ranked last |
| Accessibility | WCAG-checked contrast, colour-blind-safe (shape + colour), alt text, tab order |

---

## Repository structure
```
├── README.md                          ← this file
├── .gitignore
├── round-1-goodnight-inn/
│   ├── GoodnightInn.pbip              ← open this in Power BI Desktop
│   ├── GoodnightInn.Report/           report pages and visuals (PBIR)
│   ├── GoodnightInn.SemanticModel/    tables, relationships, DAX (TMDL)
│   ├── cover.png                      submission cover
│   ├── Brand.png                      page 1 screenshot
│   ├── Investment.png                 page 2 screenshot
│   └── data/                          dataset location (not committed)
└── round-2-second-earth/
    ├── SecondEarth.pbip               ← open this in Power BI Desktop
    ├── SecondEarth.Report/            report pages and visuals (PBIR)
    ├── SecondEarth.SemanticModel/     tables, relationships, DAX (TMDL)
    ├── assets/
    │   ├── SecondEarth_pages.png      both pages, stacked
    │   ├── Census.png                 page 1 screenshot
    │   ├── shortlist.png              page 2 screenshot
    │   └── icon_*.png                 KPI icons
    └── data/                          dataset location (not committed)
```

## How to open a report
1. Download that round's dataset from the challenge page and place it in the round's `data/` folder.
2. Open the round's `.pbip` file with Power BI Desktop.
3. If refresh fails: *Transform data → Data source settings → Change Source* and point to the file in `data/`.

The datasets are provided by Microsoft for the contest and are not redistributed here.

## Tools
Power BI Desktop · DAX · Power Query · SVG · Git

## Links
- 📋 [Official contest page](https://community.fabric.microsoft.com/blog/community_blog/power-bi-dataviz-world-championships-the-road-to-atlanta-starts-here/5380736)
- 🏆 [Round 1 submission](https://community.fabric.microsoft.com/discussions/pbi_contestsgallery/goodnight-inn--full-rooms-fading-loyalty-a-41m-plan-to-win-guests-back/5423007)
- 🪐 [Round 2 submission](https://community.fabric.microsoft.com/discussions/pbi_contestsgallery/find-us-a-second-earth/5460877)
- 💼 [LinkedIn – Reham Essa](https://www.linkedin.com/in/reham-essa-/)

---
**Reham Essa** · Data Analyst / BI Developer · Microsoft Certified: PL-300, DP-700
