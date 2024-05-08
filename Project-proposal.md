# Trend of Currency
Nantawan Paramapooti

## Summary
Predict future currency exchange rate based on other currencies. 
## Description
From the ‘Foreign Exchange Rates 2000-2019’ database, see their relationship between currencies, calculate currency value with current currency rate, and predict whether if currency will have more value than the other in the future

While in the future column, it predicts whether your currency will be worth less or more than that currency in the future

Graphs may be different.

![image](https://github.com/Karczel/Trend-of-Currency/assets/92095164/79d42bf9-dd3d-4cc7-9558-37cfc7389f4a)


* click on currency in the scroll text bar to get comparison graph and change currency to exchange to
* a new column will be added to represent the rating representation of relationship of similarity between trend of currency between the two of them, for example, if there is no discernable similarity in currency slope, the rating is 0, if it is very similar directly, it gets a rating of 2, if it is similar inversely it gets a rating of -2, furthermore, there will be a button to filter out the currency with similar relationship rating of 0
* change to future column:  it is now the prediction whether that currency will increase or decrease based on the first regression constant averaged from 2016-2019


## Main Features
* Choose currency to see compared values and predictions (default currency ‘a’)
* Calculate money in new currency based on current exchange rate and user input in left field
* Get comparison graphs based on main currency and currency to exchange to
* See how similar trend of currencies are based on slope of exchange value rating grouped by year, using mode as the representation value of similarity 


## Data Used

Dataset: Foreign Exchange Rates 2000-2019
Link: https://www.kaggle.com/datasets/brunotly/foreign-exchange-rates-per-dollar-20002019

### Preview of dataset
![image](https://github.com/Karczel/Trend-of-Currency/assets/92095164/857e22f6-52eb-4d2c-8a15-0795be80f0c6)

### Data dictionary

<b id="docs-internal-guid-d9b78134-7fff-ee15-d125-c1e96e5a7a2c" style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-weight: normal;"><div dir="ltr" align="left" style="margin-left: 36pt;">
Column | Purpose
-- | --
Index | Index of values in list
Time Series | Date
From AUSTRALIA to THAILAND | exchange rate of each country to US Dollar

</div></b>

**We will use every column but index to make comparison graphs from this dataset.**

**we will use data From AUSTRALIA to THAILAND column to compare correlation and create distribution graph**

* Currency exchange rates and Currency name that went under the rating of similarity should show the bar graph 
> To compare the rating of similarity exchange rates between currencies, to see whether the base currency affects the other currency in the bar graph, directly or inversely, and affects by a lot or by little.

> So when the exchange rate of a currency unexpectedly increases or decreases, we can predict how each currency might be affected based on the other currency.

> The rating of similarity is given based on conditions briefly explained in the mock-up section, and I’ve given the code for processing the data to clarify how we get ‘rating of similarity’

* Currency name and Time(year) should show the line graph
> To show the trend of currency exchange rate
* Currency exchange rates and Currency name that went under the rating of similarity should show the Correlation heatmap
> To show the intensity of how similar each trend of currency are
* Currency exchange rates and Currency name should show histogram (between a currency and b currency)
> To show the range that currency rate have fluctuate and the most common exchange rate from mode to tell which currency is poor or richer most of the time from 2000-2019
 

### Here is the code for how rating of similarity works (on pandas data frame):

```
# get slope of each graph
# per year
# first is null as slope at (0,0) == 0/0


def calc_slope(x):
   slope = np.polyfit(range(len(x)), x, 1)[0]
   return slope


result = df.rolling(31536000, min_periods=2).apply(calc_slope)


def assign_rating(base_value, other_value):
 base_sign = 1 if base_value >= 0 else -1
 other_sign = 1 if other_value >= 0 else -1
 diff = abs(base_value - other_value)


 if base_sign == other_sign:
     if diff < 0.0001:
       return 2
     elif diff < 0.01:
       return 1
 else:
      if diff < 0.0001:
       return -2
      elif diff < 0.01:
       return -1
 return 0


# Australian currency as base to compare to
ratings_df = pd.DataFrame(index=df.index, columns=df.columns[1:])
for idx, row in result.iterrows():
   ratings_df.at[idx, ‘Time Series’] = row[‘Time Series’]
   base_value = row['AUSTRALIA - AUSTRALIAN DOLLAR/US$']
   for col in result.columns[1:]:
       other_value = row[col]
       rating = assign_rating(base_value, other_value)
       ratings_df.at[idx, col] = rating

```
Rating output:
![image](https://github.com/Karczel/Trend-of-Currency/assets/92095164/737fe34e-34a3-4273-9f7c-c9b5b2c88241)


Then we select mode of each column as our rating representation



### Reference code:
https://stackoverflow.com/questions/42138357/pandas-rolling-slope-calculation
