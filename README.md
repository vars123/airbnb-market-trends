# Exploring Airbnb Market Trends in New York City

An exploratory look at 25,209 New York City Airbnb listings from 2019. The data comes in three formats (CSV, Excel and TSV) and is combined with pandas.

This is an exploratory analysis.

## Data

| File | Contents |
|---|---|
| `data/airbnb_price.csv` | Listing ID, nightly price, borough and neighborhood |
| `data/airbnb_room_type.xlsx` | Listing ID, description, room type |
| `data/airbnb_last_review.tsv` | Listing ID, host name, last review date |

## Key results

- Last review dates run from 1 Jan 2019 to 9 Jul 2019.
- 11,356 listings (about 45%) are private rooms.
- The average price is $141.78 a night. The median is $105.
- Manhattan has the highest median price ($149), followed by Brooklyn ($95).
- Entire homes have a median of $159, private rooms $70 and shared rooms $41.

## Tools

Python, pandas, NumPy

## How to run

Open `notebook.ipynb` in Jupyter and run all cells. Keep the `data/` folder in the same place as the notebook.
