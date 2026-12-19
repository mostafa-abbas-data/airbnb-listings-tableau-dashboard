# Airbnb Listings: Pricing & Revenue Dashboard in Tableau

A Tableau dashboard built on Airbnb listings data: how price changes with the number of bedrooms, how price differs by zipcode, and how revenue accumulates over the year.

**Tools:** Tableau Public

**Dashboard:** [AirBnB Full Project on Tableau Public](https://public.tableau.com/app/profile/mostafa.abbas4775/viz/AirBnBFullProject_17958777266470/Dashboard1)

---

## Project Goals

1. Practise the Tableau side of the analysis workflow: connect a real dataset, build worksheets, and put them together in one dashboard.
2. Answer the questions a host or an investor would ask first: what does a listing cost by size, where are the expensive areas, and how much does a listing earn over a year?

## Dataset

Airbnb listings for Seattle, 2016, from the public Airbnb Listings 2016 dataset on Kaggle. One row per listing, with the property details (bedrooms, room type, location, zipcode), the price, and the calendar of availability used for the revenue figures.

The data was used as published for the dashboard; it was not cleaned as a separate step in SQL the way the other projects in this profile were.

## Files

This repository holds the documentation for the project. The Tableau workbook is **available on request**, and the finished dashboard is published on Tableau Public (link above).

| File | What it is |
|---|---|
| `README.md` | Project documentation (this file) |

## Dashboard

The dashboard combines four views:

1. **Avg Price Per Bedroom** — a bar chart of average price for 1 to 6 bedrooms, with the price labelled on each bar.
2. **Price Per Zipcode** — a filled map of the listings by zipcode, coloured and labelled by average price, so the expensive neighbourhoods stand out.
3. **Price by Zipcode** — the same comparison as a bar chart, sorted, for the zipcodes that have enough listings.
4. **Revenue For Year** — a line chart of cumulative revenue across the year.

There is also a bedroom filter card that narrows the other views to a chosen number of bedrooms.

## Key Findings

**Price by number of bedrooms**

| Bedrooms | Average price |
|---|---|
| 1 | 96.2 |
| 2 | 175.4 |
| 3 | 249.7 |
| 4 | 315.4 |
| 5 | 450.0 |
| 6 | 584.8 |

- Price rises with every extra bedroom, and roughly in proportion to size: a 6-bedroom listing costs about six times a 1-bedroom one (584.8 against 96.2).
- The jump from 1 to 2 bedrooms is the largest in percentage terms (about +82%), then it grows more steadily from there.

**Price by zipcode**
- Average price per zipcode varies widely across the city, and the map and the sorted bar chart make the ranking easy to read at a glance.

**Revenue over the year**
- Cumulative revenue climbs steeply from the start of the year and then flattens out in the second half, ending the year at roughly 2 million.

## Skills Shown

Tableau worksheets and dashboards · bar charts with labels · filled maps by zipcode · calculated average price · cumulative line chart · filters applied across a dashboard · publishing to Tableau Public

## Notes

- Figures are rounded to one decimal place, as shown on the dashboard.
- This is a 2016 snapshot of one city. The prices are not current and should not be read as today's market.
