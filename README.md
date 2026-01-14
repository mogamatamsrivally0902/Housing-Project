# Housing-Project

# 🏠 Housing Market Sales & Price Analytics Using Power BI

### Dashboard Link  
https://app.powerbi.com/groups/cc4f98a0-8163-4d77-b3d3-90b399e9f578/reports/debb244e-2d5a-4a6b-99ec-2bbb62abf2d1/c9079aee80140c69680b?experience=power-bi

---

## 🧩 Problem Statement

This project provides a comprehensive **housing market analysis** to evaluate sales performance, pricing trends, regional demand, and house-type behavior.  
The dashboard helps stakeholders understand **market growth, pricing efficiency, and key factors influencing house prices**.

The analysis supports:
- Real estate investment decisions  
- Market trend forecasting  
- Pricing strategy optimization  
- Regional and house-type comparison  

---

## 🛠 Tools & Technologies Used

- Google BigQuery  
- Power BI Desktop  
- Power BI Service  
- Power Query Editor  
- DAX (Data Analysis Expressions)  
- CSV Dataset  

---

## 📂 Dataset Information

- **Housing Data.csv** – Contains housing sales, pricing, regional, and property attributes  

### Data Source & Integration
- Dataset was imported into **Google BigQuery**
- A replica table named **test** was created
- Business rule applied:
  - Wherever **number of rooms = 3**, the **sqm value was set to 100**
- Final table was imported into **Power BI** using Google BigQuery connector

---

## 🔄 Data Cleaning & Transformation (Power Query)

- Replaced **null values** with most frequent values:
  - `inflation` → **1.85**
  - `mortgage_credit_bonus %` → **1.47**
- Replaced empty values in `city` column with **"unknown"**
- Verified data types and cleaned inconsistencies
- Loaded transformed data into Power BI model

---

## 📐 Calculated Columns

### Offer Price
```DAX
Offer Price =
(100 * Housing[purchase_price]) /
(100 - Housing[%_change_between_offer_and_purchase])
````

### Age (Used in Key Influencers)

```DAX
Age =
YEAR(Housing[date].[Date]) - Housing[year_build]
```

---

## 📊 DAX Measures – KPI 1 (Sales & Growth Analysis)

### Year-over-Year Sales Growth

```DAX
YOY_Sales_Growth =
VAR CurrYearSales =
    CALCULATE(
        SUM(Housing[purchase_price]),
        YEAR(Housing[date]) = YEAR(MAX(Housing[date]))
    )
VAR PrevYearSales =
    CALCULATE(
        SUM(Housing[purchase_price]),
        YEAR(Housing[date]) = YEAR(MAX(Housing[date])) - 1
    )
RETURN
IF(
    PrevYearSales <> 0,
    (CurrYearSales - PrevYearSales) / PrevYearSales,
    BLANK()
)
```

### Median Sales Price Change

```DAX
Median Sales Price Change =
VAR CurrMedianPrice =
    MEDIANX(
        FILTER(
            Housing,
            YEAR(Housing[date].[Date]) =
            YEAR(MAX(Housing[date].[Date]))
        ),
        Housing[purchase_price]
    )
VAR PrevMedianPrice =
    MEDIANX(
        FILTER(
            Housing,
            YEAR(Housing[date].[Date]) =
            YEAR(MAX(Housing[date].[Date])) - 1
        ),
        Housing[purchase_price]
    )
RETURN
IF(
    PrevMedianPrice <> 0,
    (CurrMedianPrice - PrevMedianPrice) / PrevMedianPrice,
    BLANK()
)
```

### Units Sold in Latest Year & Quarter

```DAX
Units Sold in latest Year & Quarter =
CALCULATE(
    DISTINCTCOUNT(Housing[house_id]),
    YEAR(Housing[date]) = YEAR(MAX(Housing[date])) &&
    QUARTER(Housing[date]) = QUARTER(MAX(Housing[date]))
)
```

### Last 12 Months Sales

```DAX
Last 12 Month Sales =
CALCULATE(
    SUM(Housing[purchase_price]),
    DATESINPERIOD(
        Housing[date],
        MAX(Housing[date]),
        -12,
        MONTH
    )
)
```

---

## 📊 DAX Measures – KPI 2 (Market & Pricing Analysis)

### Sales by Region

```DAX
Sales by Region =
CALCULATE(
    SUM(Housing[purchase_price]),
    ALLEXCEPT(Housing, Housing[region])
)
```

### Total YTD Sales

```DAX
TotalYTDSales =
TOTALYTD(
    SUM(Housing[purchase_price]),
    Housing[date].[Date]
)
```

### Average Price per SQM

```DAX
Average Price SQM =
AVERAGE(Housing[sqm_price])
```

### Offer to SQM Ratio

```DAX
Offer to SQM Ratio =
DIVIDE(
    SUM(Housing[Offer Price]),
    SUM(Housing[sqm])
)
```

---

## 📊 Dashboard Pages Overview

### 1️⃣ House Market Overview

* Median sales price change by region
* Units sold (latest year & quarter)
* Last 12 months total sales
* Offer price vs purchase price relationship
* YOY sales growth by sales type

### 2️⃣ Sales Performance

* Sales by region comparison
* Key Influencers analysis (Age impact on price)
* Offer-to-SQM ratio by sales type
* Average price per SQM by region
* Time-based YTD sales table

### 3️⃣ House Type Analysis

* Average offer vs purchase price by house type
* Inflation, interest & yield impact by house type
* SQM vs SQM price comparison across house types
* Dynamic filters for area, city, sales type, and region

---

## 📸 Dashboard Snapshots

### Page 1 – House Market Overview
![House Market Overview](House_Market_overview.png)

### Page 2 – Sales Performance
![Sales Performance](Sales_performance.png)

### Page 3 – House Type Analysis
![House Type Analysis](House_type_analysis.png)


## 🔍 Key Insights

* Zeeland and Jutland contribute the highest regional sales
* Median price growth varies significantly across regions
* Apartments show higher SQM prices compared to other house types
* Property age is a strong driver influencing purchase price
* Offer price and purchase price show a strong positive correlation
* Family sales show negative YOY growth compared to auction sales
* Inflation and interest rates impact housing prices differently by house type

---

## 🚀 Deployment

* Report published to **Power BI Service**
* Connected to **Google BigQuery**
* Interactive dashboard accessible via shared link

---

## ✅ Conclusion

This project delivers an **end-to-end housing market analytics solution** using BigQuery and Power BI.
It demonstrates advanced data transformation, DAX modeling, KPI design, and interactive dashboard development to derive actionable real estate insights.
