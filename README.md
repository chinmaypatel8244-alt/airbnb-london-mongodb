# London Airbnb Listings: a Medallion Pipeline in MongoDB Atlas

Final project for **Big Data Tools and Techniques** (Fall 2026), by Chinmay Patel.

This project loads 91,954 London Airbnb listings (90 columns) into **MongoDB Atlas** and processes them through the **Medallion architecture**:

```
listings.csv.gz ──► BRONZE ──► SILVER ──► GOLD ──► Matplotlib charts
                    raw data    cleaned    aggregated
```

| Layer | MongoDB collection(s) | Contents |
|---|---|---|
| Bronze | `bronze_listings` | 91,954 raw listings, loaded unchanged (all 90 columns) |
| Silver | `silver_listings` | 59,337 cleaned listings: de-duplicated, correctly typed, invalid rows removed, 30 analysis fields, indexed |
| Gold | `gold_by_neighbourhood`, `gold_by_room_type`, `gold_price_vs_rating`, `gold_top_hosts`, `gold_superhost`, `gold_availability` | Results of MongoDB aggregation pipelines |

## Why MongoDB
- Each Airbnb listing is a self-contained record with ~80 optional and messy fields. A document database stores it as-is, without designing a table schema first.
- Raw (bronze) and cleaned (silver) data live side by side in the same database.
- The aggregation pipeline (`$group`, `$bucket`, `$median`, `$sort`, `$project`) builds the gold layer inside the database.
- Atlas runs it as a managed, distributed cluster (a replica set of 3 nodes).

## Dataset
[Inside Airbnb](https://insideairbnb.com/get-the-data/), London, England, detailed listings data (`listings.csv.gz`), scraped 17 September 2026. Licensed under CC BY 4.0.
The data file is not included in this repository because of its size. Download it into the `data/` folder to run the notebook.

## Repository structure
```
airbnb-mongodb/
├── notebooks/airbnb_medallion.ipynb   # the whole pipeline: bronze → silver → gold → charts
├── charts/                             # PNG charts produced by the notebook
├── data/                               # put listings.csv.gz here (not committed)
├── requirements.txt
└── README.md
```

## How to run
1. Create a free MongoDB Atlas cluster, a database user, and allow your IP address under Network Access.
2. Download `listings.csv.gz` for London from Inside Airbnb into `data/`.
3. Install the requirements:
   ```bash
   python3 -m venv venv
   source venv/bin/activate
   pip install -r requirements.txt
   jupyter notebook
   ```
4. Open `notebooks/airbnb_medallion.ipynb` and run all cells. The first cell asks for your Atlas connection string, so no password is stored in the code.

## Cleaning steps (bronze → silver)
1. Remove exact duplicate rows and duplicate listing ids
2. Convert types: price text (`"$1,250.00"`) to number, percentages (`"95%"`) to numbers, `t`/`f` to booleans, text dates to dates
3. Remove rows missing price, room type, neighbourhood or location
4. Remove invalid or extreme values: price outside £10–£2,000 per night, 0 guests, minimum stay over 365 nights, coordinates outside London

## Key findings
- **Where the listings are:** Westminster (7,747), Kensington and Chelsea (4,575) and Camden (4,218) hold 28% of all cleaned listings.
- **Most expensive areas:** Westminster (median £281/night) and the City of London (£280) are the most expensive areas with 200+ listings.
- **Room types:** 68% of listings are entire homes (average £284/night); 32% are private rooms (average £103).
- **Price vs rating:** ratings rise steadily with price, from 4.60 for £10–49 listings to 4.77 above £1,000, while cheaper listings get more reviews.
- **Hosts:** the largest host runs 489 listings. Superhosts (25% of listings) average a 4.85 rating vs 4.59 for regular hosts.
- **Availability:** 44% of listings are available 271+ days a year, which suggests many are full-time rentals rather than occasional home-sharing.

## Data quality notes
- No duplicate rows or listing ids were found.
- 32,049 listings (35%) were removed because a required field (mostly price) was empty; 568 more had invalid values.
- The `host_since` column is completely empty in this scrape, so a planned "new hosts per year" analysis was replaced with listing availability.

## Charts
| | |
|---|---|
| ![](charts/1_listings_by_neighbourhood.png) | ![](charts/2_median_price_by_neighbourhood.png) |
| ![](charts/3_room_types.png) | ![](charts/4_rating_by_price_band.png) |
| ![](charts/5_top_hosts.png) | ![](charts/6_availability.png) |

![](charts/7_price_map.png)

## Tools
Python 3, pandas, PyMongo, MongoDB Atlas (free M0 cluster), Matplotlib, Jupyter Notebook.
