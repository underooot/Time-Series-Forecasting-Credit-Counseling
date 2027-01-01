# Time Series Forecasting: Credit Counseling Clients

Monthly demand forecasting for a credit counseling agency, comparing eight models in Excel.

## Business problem

Consumer Credit Counseling (CCC) helps people who are struggling with debt. The number of new clients changes every month. With too few counselors, people in trouble wait longer. With too many, the agency pays for idle staff.

**Question:** how many new clients should CCC plan for in each month from April to December 1993?

**Who uses the answer:** the manager who plans counselor staffing and budget.

## Result

**Holt-Winters was the best of the eight models. Its RMSE was 29% lower than the naive forecast, and its average error was 13.4%.**

![Actual clients, Holt-Winters fit and forecast](images/holt_winters_forecast.png)

| Model | RMSE | MAPE |
|---|---|---|
| **Holt-Winters** | **20.9** | **13.4%** |
| Holt | 23.0 | 14.4% |
| Exponential smoothing (0.1) | 23.1 | 14.4% |
| 12-month moving average | 23.8 | 15.1% |
| 6-month moving average | 24.8 | 16.5% |
| Seasonal naive with trend | 27.9 | 17.9% |
| Seasonal naive | 29.3 | 18.9% |
| Naive | 29.6 | 19.0% |

All models are compared on the same 87 months, January 1986 to March 1993.

## Forecast

| Apr | May | Jun | Jul | Aug | Sep | Oct | Nov | Dec | Total |
|---|---|---|---|---|---|---|---|---|---|
| 143 | 140 | 148 | 145 | 144 | 138 | 155 | 147 | 129 | 1,289 |

## What CCC can do with it

- Plan for about 143 new clients a month on average.
- Keep the most counselors in October, the busiest month in the forecast.
- Schedule leave and training in December, the quietest month.
- Keep some spare capacity, because a single month can be well above the forecast.

## Method

1. Arranged 99 months of client counts, January 1985 to March 1993.
2. Built eight models with Excel formulas, from naive to Holt-Winters.
3. Used Excel Solver to find the Holt-Winters settings with the lowest error: alpha 0.10, beta 0.00, gamma 0.21.
4. Compared the models on RMSE, MPE and MAPE, then forecast nine months.

## Limitations

- The Holt-Winters settings were tuned on the same months used to measure the error, so the error on new months may be higher. The next step is to hold back the last 12 months as a test.
- The data is from a textbook case study, not from a live business.

## Files

```
CCC_Forecasting_Models.xlsx    Data, all eight models, comparison and forecast
images/                        Chart
```

## Tools

Excel (formulas, Solver), Holt-Winters, exponential smoothing, moving averages

## Team

Team project for the PGDM (Analytics) at SOIL School of Business Design. Repository by Utkarsh Suman | [LinkedIn](https://linkedin.com/in/utkarsh372)
