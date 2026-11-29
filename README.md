# Power BI Dataviz World Championships 2027

My entries for the **Power BI Dataviz World Championships 2027**, the road to the live finale at **FabCon Atlanta (March 2027)**.
Each round is a new data challenge: build a Power BI report, tell a clear story and make it accessible.

| Round | Challenge | My report | Status |
|---|---|---|---|
| **1** | 🏨 **Pillow & Key Group** – pick a hotel brand and build a five-year investment strategy | [Goodnight Inn – Full rooms, fading loyalty](#round-1--goodnight-inn-full-rooms-fading-loyalty) | ✅ [Submitted](https://community.fabric.microsoft.com/discussions/pbi_contestsgallery/goodnight-inn--full-rooms-fading-loyalty-a-41m-plan-to-win-guests-back/5423007) |
| **2** | 🪐 **Find Us a Second Earth** – explain the exoplanet census and shortlist where a telescope should look first | [Second Earth](#round-2--find-us-a-second-earth) | 🚧 In progress (closes Dec 9, 2026) |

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

🚧 *In progress – closes December 9, 2026.*

### The challenge
Lead analyst for a fictional panel choosing where a future flagship space telescope should look first, using real data from the **NASA Exoplanet Archive** (frozen November 15, 2026).

- **Page 1 – The Census:** what's out there, and how did we find it? Built for a curious public audience.
- **Page 2 – The Shortlist:** where should the telescope look first, and why? Built for the Board.

The shortlist must define "Earth-like", rank 5–25 candidates, show how certain the key measurements are, and show how much data is missing and how it was handled.

*Story, screenshots and method will be added here once the report is submitted.*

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
    ├── SecondEarth.Report/
    ├── SecondEarth.SemanticModel/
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
- 💼 [LinkedIn – Reham Essa](https://www.linkedin.com/in/reham-essa-/)

---
**Reham Essa** · Data Analyst / BI Developer · Microsoft Certified: PL-300, DP-700
