# META Stock Price and Trading Volume Analysis

I used Python to analyze META’s historical closing prices and trading volume.
I explored how both changed over time and used K-means to group trading days
with similar characteristics.

## Stock Price and Trading Volume

I handled missing values, removed duplicates, converted the date column to
a datetime format, and sorted the records before charting price and volume.

### Closing price over time

![Line chart of META closing prices in USD](<META Stock Closing Price Over Time.png>)

*Closing prices climbed through much of 2021 and fell sharply in early 2022.*

### Daily trading volume

![Column chart of META daily trading volume](<META Volume Traded over Time.png>)

*February 3, 2022 had the highest trading volume in the dataset, with
188,119,900 shares traded.*

- [View the stock price and trading volume notebook](meta-stock-price-volume-analysis.ipynb)
- [View the analysis presentation (PDF)](<META Stock Data Analysis _Astha.pdf>)

## Trading Patterns with K-Means

I grouped trading days into three clusters using daily percentage price change,
volatility, and trading volume. I compared the clusters to see how those
characteristics varied across groups.

[View the K-means notebook](meta-trading-patterns-kmeans.ipynb)

## Data Source

[Kaggle — Google, Apple, and Facebook Stock Price Data](https://www.kaggle.com/datasets/vainero/google-apple-facebook-stock-price)
