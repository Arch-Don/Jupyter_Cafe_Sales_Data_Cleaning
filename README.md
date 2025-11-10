# Cafe_Sales Data Cleaning

## Data Source: [Dirty_Cafe_Sales_csv](/dirty_cafe_sales.csv)

# Introduction
Data Cleaning is an important factor for creating good data visualization. I took up this task to sharpen my skills on data cleaning to make my data aggregation and story telling more effective 

## Major Dirts In The Data
- **UNKNOWN**
- **NaN**
- **ERROR**

## Data .info() Before Cleaning
![Data Info Before Cleaning](/Image/Before_clean.png)

## How I Cleaned The Data
- Filtered Out The ***Unique*** Item Sold By The Cafe and their respective ***prices***
    - coffee = $2.0
    - cake = $3.0
    - cookie = $1.0 
    - salad = $5.0
    - smoothie = $4.0 
    - sandwich = $4.0
    - juice = $3.0
    - Tea = $1.5
- Fixed ***'missing Item values'*** using *@Price*,where the *@price* is given but the *@item* is not given
- Solved for ***missing  total_spent*** if *@quantity* and *@price_per_unit* contain valid values. Multiplied *@quantity* * *@price_per_unit*
- Solved for  ***missing price_per_unit*** if *@total_spent* and *@quantity* has a valid value. Divided  *@total_spent* / *@quantity*
- Solved for ***missing quantity*** if *@total_spent* and *@price_per_unit* has a valid value.Divided  *@total_spent* / *@price_per_unit*
- Fixed ***'missing prices'*** using *@Item*,where the *@item* is given but the *@Price* is not given
- Filtered The ***Unique Payment Method***
    - Credit Card
    - Cash
    - Digital Wallet
- Used Python Random in a customized function to fill ***missing payment method*** since there was no logic to determine it and I did not intend to use it for my analysis
- I repeated the above step for ***missing transaction_date***
- I filled rows with no clues on how to clean it by using the mean of items,mean of prices and random date and random payment option

## Data .info() After Cleaning
![Data Info After Cleaning](/Image/After_clean.png)

## Graph Of Total Quantity Sold Per Item
![Total_Quantity_Sold_Per_Item](/Image/Quntity_Per_Item.png)

## 🛠Skill used
- 🐼Python Pandas
- 🐍Python Numpy
- 🧠Custom function to effectively deal with **UNkOWN** and **ERROR**
- 📊matplotlib.pyplot for visualization
