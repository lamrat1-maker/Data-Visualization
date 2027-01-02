# Airbnb in Milan around the 2026 Winter Olympics

Project work for the course Data Visualization 2026/27, University of Milano-Bicocca.

This project looks at Airbnb in Milan around the Milano-Cortina Winter Olympics (6 to 22 February 2026): when guest reviews went up, where the listings are and who runs them.

![Guest reviews per month in Milan, January 2023 to August 2026. February 2026 is marked with 25,994 reviews.](charts/chart1_monthly_reviews.png)

## Questions and answers

| | Question | Answer |
|---|---|---|
| Q1 | Did Airbnb stays in Milan jump during the Milano-Cortina Winter Olympics 2026 and which neighbourhoods saw the biggest rise? | Reviews grew 78% in February 2026 compared with February 2025. The median of the other months is 24%. Buenos Aires - Porta Venezia - Porta Monforte had the biggest rise, 1,158 more reviews. |
| Q2 | Which parts of Milan have the most Airbnb listings for every 1,000 people who live there? | Duomo, with 113 listings per 1,000 residents. The city has 18. |
| Q3 | How many of Milan's Airbnbs are whole flats run by hosts with lots of listings and how many are locals renting out a spare room? | 10,359 listings (40.9%) are whole flats run by hosts with 6 or more listings. Private rooms of hosts with one listing are 958 (3.8%). |

## Charts

| | Chart | Question | Tool |
|---|---|---|---|
| 1 | [February 2026 broke the seasonal pattern of Airbnb in Milan](charts/chart1_monthly_reviews.png) | Q1 | Python (matplotlib) |
| 2 | [Reviews in February grew 78%, more than in any other month](charts/chart2_growth_vs_2025.png) | Q1 | Python (matplotlib) |
| 3 | [Ten neighbourhoods had 49% of February's extra reviews](charts/chart3_feb_change_by_nil.png) | Q1 | Python (matplotlib) |
| 4 | [Duomo: 113 listings per 1,000 residents, six times the city](charts/chart4_listings_per_1000_map.png) ([interactive](https://datawrapper.dwcdn.net/DMQGo/2/)) | Q2 | Datawrapper |
| 5 | [4 in 10 listings are entire homes run by hosts with 6+ listings](charts/chart5_room_type_by_host.png) ([interactive](https://datawrapper.dwcdn.net/7C9Fn/2/)) | Q3 | Datawrapper |

## Folders

| Folder | Content |
|---|---|
| [`raw/`](raw/) | The original data: sources, versions and known problems |
| [`exercises/`](exercises/) | The notebooks, the cleaned data and the reports of the exercises |
| [`charts/`](charts/) | The five final charts |
| [`docs/`](docs/) | Introduction, research context and classification of the variables |
| [`ai/`](ai/) | Documents about the use of AI |
| [`project_work/`](project_work/) | The slides and the PDF of the project work |

## Data

| Data | Source | Licence |
|---|---|---|
| Listings and reviews, 19 September 2026 | [Inside Airbnb](https://insideairbnb.com/get-the-data/) | CC BY 4.0 |
| Residents by neighbourhood, 31 December 2025 (ds27) | [Comune di Milano](https://dati.comune.milano.it/dataset/ds27-popolazione-residenti-cittadinanza-quartiere-serie-storica) | CC BY 4.0 |
| Borders of the 88 neighbourhoods (ds964) | [Comune di Milano](https://dati.comune.milano.it/dataset/ds964-nil-vigenti-pgt-2030) | CC BY 4.0 |

To run the notebooks, download these files and save them in `raw/`:

1. `listings.csv.gz` and `reviews.csv.gz`: Inside Airbnb, Milan, 19 September 2026, detailed data.
2. `ds27_pop_sto_quartiere.csv`: unzip the CSV file of the ds27 page.
3. `ds964_nil_wm.geojson`: the GeoJSON file of the ds964 page.

## How to run

Python 3.13. Install the libraries:

```
pip install pandas numpy matplotlib shapely folium notebook
```

Run the notebooks from the `exercises/` folder in this order:

1. `01_look.ipynb`, `02_clean.ipynb`, `03_clean_review.ipynb`: look at the data and clean them
2. `04_check_map.ipynb`, `05_check_borders.ipynb`: check the neighbourhoods
3. `q1_reviews.ipynb`, `q2_listings_per_1000.ipynb`, `q3_hosts.ipynb`: answer the three questions
4. `11_accessibility_check.ipynb`: check the colours of the charts

Charts 4 and 5 are made in Datawrapper with the tables `q2_listings_per_1000.csv` and `q3_room_type_by_host_size.csv` in `exercises/charts/`.

## Limits

- Reviews are not stays. Not every guest writes a review.
- The rise happened in the month of the Olympics but this does not prove that the Olympics caused it.
- Listings that closed before September 2026 are missing, more from 2025 than from 2026. So the growth can look bigger than it was.
- Airbnb moves the position of each listing by up to about 150 metres. Small differences between neighbourhoods are not certain.
- The data do not say if a host is a local.

## Licence

My charts, texts and notebooks are licensed under [CC BY 4.0](LICENSE). The data belong to Inside Airbnb and Comune di Milano, who publish them under CC BY 4.0.
