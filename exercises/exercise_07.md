# Log of my tests with tools

Exercise 7 · Tests with several tools and libraries · Mandatory

**Project work.** Airbnb in Milan around the 2026 Winter Olympics. Data: Inside Airbnb, Milan, 19 September 2026 (25,338 listings and their reviews), and the residents (ds27) and boundaries (ds964) of the neighbourhoods, from Comune di Milano. Questions: did Airbnb stays jump during the Olympics, and where (Q1); which neighbourhoods have the most listings per 1,000 residents (Q2); how many listings are whole flats run by hosts with lots of listings, and how many are locals renting out a spare room (Q3)?

**Before uploading the data to an online tool.** Datawrapper: the data go to the service, and a chart is private until I publish it. I uploaded only totals by neighbourhood and by host size, with no personal data. I checked on its [FAQ](https://www.datawrapper.de/faq) and [pricing](https://www.datawrapper.de/pricing) pages what the free plan lets me export (a PNG, not an SVG or a PDF) on [DATE]. matplotlib runs on my computer, so nothing is uploaded.

**Where the results are.** Folder `exercises/charts/` of my repository. The code of tests 3, 4 and 5 is in `exercises/q1_reviews.ipynb`.

## The log

| Date | Tool or library (version, if known) | What I tried (chart and data) | Result (file or link) | Kept or dropped, and why |
|---|---|---|---|---|
| [28-12-2026] | Python, matplotlib 3.10.6 | Q1: reviews per month, and the ten neighbourhoods with the biggest rise in February, from the reviews before cleaning | No image kept: replaced by tests 3 and 5 | Dropped: some reviews were counted more than once (26,105 in February 2026; 25,994 after cleaning) |
| [DATE] | Datawrapper (web app, free plan) | Q2: map of listings per 1,000 residents by neighbourhood, five equal steps | [ADD IMAGE] | Dropped: Duomo (113) stretches the scale, so most neighbourhoods have the same pale colour |
| [28-12-2026] | Python, matplotlib 3.10.6 | Q1: reviews per month, with February 2026 marked, from the clean reviews | `charts/chart1_monthly_reviews.png` | Kept: it shows the jump in the month of the Olympics (25,994 reviews in February 2026) |
| [28-12-2026] | Python, matplotlib 3.10.6 | Q1: change of each month on the same month of 2025, from the clean reviews | `charts/chart2_growth_vs_2025.png` | Kept: it compares February with the other months (14,639 to 25,994, +77.6%) |
| [28-12-2026] | Python, matplotlib 3.10.6 | Q1: bar chart of the ten neighbourhoods with the biggest rise in February, from the clean reviews | `charts/chart3_feb_change_by_nil.png` | Kept: it shows where the rise was biggest (Buenos Aires - Porta Venezia - Porta Monforte first, +1,158) |
| [DATE] | Datawrapper (web app, free plan) | Q2: the same map as test 2, with steps at 5, 10, 20 and 40; the title says the message | [ADD IMAGE AND LINK] | Kept: the dark centre and the lighter edges are clear; Duomo is first with 113 |
| [DATE] | Datawrapper (web app, free plan) | Q3: stacked bars of listings by host size (1, 2-5, 6+) and room type; whole flats in the strongest colour | [ADD IMAGE AND LINK] | Kept: it shows that whole flats from hosts with 6+ listings are the biggest group (10,359 of 25,338) |

## Summary

- 7 tests: two tools or libraries (matplotlib and Datawrapper). I planned the charts directly in the tools, without a paper sketch.
- Kept for the project work: tests 3, 4 and 5 (matplotlib) and tests 6 and 7 (Datawrapper): two different tools, as the course rules ask. Dropped, each with its reason: tests 1 and 2.

**Use of AI in these tests.** Tests 1, 3, 4 and 5: Claude wrote the matplotlib code. Tests 2, 6 and 7: Claude prepared the data files and suggested the chart types, the steps of the map and the texts; I made the charts in Datawrapper. Claude also wrote the first draft of this log. I checked that [WHAT YOU CHECKED, for example: the bars of test 7 show 8,101, 3,849 and 10,359 whole flats]. These uses are rows of the Generative AI Usage appendix of my project work.
