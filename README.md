# NYC Green Taxi EDA

Exploratory data analysis of New York City green taxi trips in May 2022. The project looks at when and where trips start, how base fares relate to trip distance and time, and what the recorded card tips show.

## Data and preparation

The source file contains **76,891 records**. The analysis uses **76,874 records** with pickups in May. The notebook checks missing fields, payment records, and unusual distances and trip times. It sets unreliable measurements to missing and uses separate filters for fare, speed, and tip calculations.

[NYC Taxi & Limousine Commission trip record data](https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page)

## Key findings

- **Pickup activity.** The busiest pickup hour was **18:00–18:59**, with **5,650 records** across May. Thursday had the highest average number of pickups per day.
- **Pickup zones.** The five busiest zones accounted for **46.3%** of pickups with a mapped zone.
- **Base fares.** Among eligible records, the Pearson correlation with base fare was **0.89** for distance and **0.80** for trip time.
- **Card tips.** The median tip was **20%** of the recorded bill before tip among eligible card-payment records.

## Files

- `NYC_Green_Taxi.ipynb` contains the analysis, tables, charts, and findings.
- `data/green_tripdata_2022-05.parquet` contains the May 2022 source records.

## Run the analysis

Open the notebook in Google Colab or Jupyter and run the cells from top to bottom. It uses Python 3, NumPy, pandas, and Matplotlib, and the setup cell installs PyArrow. Internet access is needed to load the trip records and taxi zone lookup.
