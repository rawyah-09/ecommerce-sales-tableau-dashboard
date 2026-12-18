# E-commerce Sales Dashboard (Tableau)

An interactive Tableau dashboard that analyzes e-commerce sales: when,
who, what, and where customers buy. Final project for the Data
Visualization course, Data Science Department, Umm Al-Qura University.

![Dashboard](images/dashboard.png)
## Screenshots

### Month-Wise Revenue
![Month-Wise Revenue](images/Renvenue%20per%20month.png)

### Age-Wise Sales
![Age-Wise Sales](images/Total%20Sales%20by%20Age.png)

### Gender-Wise Sales
![Gender-Wise Sales](images/revenue%20per%20category%20per%20gender.png)

### Revenue per State
![Revenue per State](images/get%20revenue%20per%20state.png)
## Dataset
E-commerce orders dataset from Kaggle ([link](https://www.kaggle.com/datasets/nhiyen/sales-data-fy-2020-2021)):
286,392 records and 36 columns, October 2020 to September 2021.
Two derived columns were added: Male Revenue and Female Revenue.
The raw data is not included in this repository because it contains
personal customer information.

## Dashboard views
| View | Chart | Purpose |
| --- | --- | --- |
| Month-Wise Revenue | Line chart | Revenue trend over time |
| Age-Wise Sales | Vertical bar chart | Compare revenue across age groups |
| Gender-Wise Sales | Diverging bar chart | Female vs. male revenue by category |
| Revenue per State | Filled map | Compare states; top-selling product in the tooltip |

**Interactivity:** a Category filter that updates all views, plus dashboard
actions on age group, region, and state.

## Key insights
- Total revenue: $233.7M. December 2020 is the peak month ($57.7M, 24.7% of the year).
- Age 30-40 generates the most revenue ($44.8M), followed by 60-70 ($41.1M).
- Revenue is almost evenly split by gender (female $116.7M, male $117.0M);
  Mobiles & Tablets dominate for both.
- Texas leads all states ($15.5M), followed by California ($13.9M).

## Limitations
- Revenue includes canceled and refunded orders (about 63.5% of the total),
  so the dashboard shows ordered revenue, not realized revenue.
- Only one year of data, so seasonality cannot be confirmed.

## Files
- Data_Visualization_Final_Report.pdf : full project report
- images/ : dashboard screenshots

## Team
Manar Alsubhi · Deema Almohamad · Rawiyah Alasmari
Supervised by Dr. Donia Badawood. All parts were completed together.

## Tools
Tableau
