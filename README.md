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

You need Python 3.13 and about 1 GB of free space. The commands are for Windows PowerShell.
 
**1. Get the repository**
 
```powershell
git clone https://github.com/lamrat1-maker/Data-Visualization.git
cd Data-Visualization
```
 
Without Git: on GitHub choose **Code > Download ZIP**, unzip it and open PowerShell in that folder.
 
**2. Download the data and save them in `raw/`**
 
| File | Where |
|---|---|
| `listings.csv.gz` and `reviews.csv.gz` | [Inside Airbnb](https://insideairbnb.com/get-the-data/), Milan, 19 September 2026, detailed data. Do not unzip them |
| `ds27_pop_sto_quartiere.csv` | [ds27 page](https://dati.comune.milano.it/dataset/ds27-popolazione-residenti-cittadinanza-quartiere-serie-storica), CSV file. Unzip it |
| `ds964_nil_wm.geojson` | [ds964 page](https://dati.comune.milano.it/dataset/ds964-nil-vigenti-pgt-2030), GeoJSON file |
 
Keep these file names. The notebooks look for them.
 
**3. Install the libraries**
 
```powershell
python -m pip install pandas numpy matplotlib shapely folium notebook
```
 
**4. Open the notebooks from the `exercises/` folder**
 
```powershell
cd exercises
python -m notebook
```
 
**5. Run them in this order, with Run All**
 
| | Notebook | What it does | What you should see |
|---|---|---|---|
| 1 | `01_look.ipynb` | Looks at the original data | 25,338 listings |
| 2 | `02_clean.ipynb` | Cleans the listings | 25,338 listings with a current neighbourhood |
| 3 | `03_clean_review.ipynb` | Counts each review once. It can take a few minutes | 3,637 rows removed, 1,167,891 left |
| 4 | `04_check_map.ipynb` | Puts 20 listings on a map | `cleaning/check-map.html` |
| 5 | `05_check_borders.ipynb` | Measures the distance from the borders | All listings inside their neighbourhood |
| 6 | `q1_reviews.ipynb` | Answers Q1 and makes charts 1, 2 and 3 | February: 14,639 to 25,994 reviews, +77.6% |
| 7 | `q2_listings_per_1000.ipynb` | Answers Q2 | Duomo: 113.1 |
| 8 | `q3_hosts.ipynb` | Answers Q3 | 10,359 whole flats, 40.9% |
| 9 | `11_accessibility_check.ipynb` | Checks the colours of the five charts | `charts/colourblind_check.png` |
 
The notebooks save their results in `exercises/charts/`, `exercises/cleaning/` and `exercises/data/clean/`.
 
**6. Charts 4 and 5**
 
They are made in [Datawrapper](https://www.datawrapper.de/), not in Python.
 
- Chart 4: a choropleth map with `raw/ds964_nil_wm.geojson` and `exercises/charts/q2_listings_per_1000.csv`. The key is `ID_NIL` in the map and `id_nil` in the table. The colour steps are 5, 10, 20 and 40.
- Chart 5: stacked bars with `exercises/charts/q3_room_type_by_host_size.csv`. Hotel rooms and shared rooms are added together.
 
**If something does not work**
 
- `No such file`: the notebook is not running from `exercises/` or a file is missing in `raw/`.
- `name 'r' is not defined`: a cell was run alone. Restart the notebook and choose Run All.
## Limits

- Reviews are not stays. Not every guest writes a review.
- The rise happened in the month of the Olympics but this does not prove that the Olympics caused it.
- Listings that closed before September 2026 are missing, more from 2025 than from 2026. So the growth can look bigger than it was.
- Airbnb moves the position of each listing by up to about 150 metres. Small differences between neighbourhoods are not certain.
- The data do not say if a host is a local.

## Licence

My charts, texts and notebooks are licensed under [CC BY 4.0](LICENSE). The data belong to Inside Airbnb and Comune di Milano, who publish them under CC BY 4.0.
