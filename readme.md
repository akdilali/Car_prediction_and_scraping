# Car Price Prediction from Scraped Listings

Scrapes used-car listings from tasit.com with Scrapy, cleans the data with pandas and trains a random forest model to predict the listing price.

## Pipeline

1. **Scraping** – `scrapy_cars/` contains the Scrapy spider that crawls listings brand by brand. Raw output: `Scraping_Cars.csv`.
2. **Cleaning** – `Data_cleaning.ipynb` turns the raw scrape into `Car_clean_data.csv` (19,476 listings, 14 columns).
3. **Preprocessing** – `Data_Preprocessing_and_Prediction.ipynb` drops unused columns, removes unrealistic values (mileage, price and model-year ranges), keeps the most common brands and one-hot encodes the categorical features.
4. **Model** – a scikit-learn `RandomForestRegressor` (700 trees) trained on a 70/30 train/test split.

## Result

R² of 0.86 on the test set.

## Run it

```bash
pip install -r requirements.txt
cd scrapy_cars
scrapy crawl Car -o Scraping_Cars.csv
```

Then open the notebooks in Jupyter. The site's layout has probably changed since 2021, so the spider may need updated selectors.

## Built with

Python, Scrapy, pandas, scikit-learn, matplotlib, seaborn
