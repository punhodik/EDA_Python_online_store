# EDA for online-store (Python)

## :red_circle: Project Overview
This project analyzes sales data of a company operating globally through both offline stores and online channels.  
The main goal was to clean the data, explore it, and identify key business insights related to sales performance, profitability, and customer behavior.

---

## :red_circle: Dataset Description
The dataset consists of three tables:
- `events.csv` — sales transactions over several years  
- `products.csv` — product categories and product codes  
- `countries.csv` — countries, regions, and their codes  

---

## :red_circle: Project Steps

### 1. Data Overview
- Explored the structure and meaning of each dataset  
- Identified key columns used to join the tables  
- Documented the dataset and relationships  

---

### 2. Data Cleaning
- Checked for missing values and analyzed their proportion  
- Handled missing data (removal or imputation based on context)  
- Fixed incorrect data types  
- Identified and removed duplicates  
  - including issues with spaces, case sensitivity, and formatting  
- Detected and analyzed anomalies in the data  

---

### 3. Data Processing
- Merged all datasets into a single dataframe  
- Removed unnecessary columns  
- Renamed columns for better readability  

---

### 4. Data Analysis & Visualization

#### Key Metrics:
- Total number of orders  
- Total revenue  
- Total profit  
- Number of countries covered  

---

### 5. Sales Analysis
Analyzed performance across:

- Product categories  
- Countries and regions  
- Sales channels (online vs offline)  

---

### 6. Order Processing Analysis
- Analyzed time between order placement and shipment  
- Compared across:
  - product categories  
  - countries  
  - regions  

---

### 7. Profit Analysis
- Investigated relationship between profit and delivery time  
- Performed aggregations and visualizations  

---

### 8. Time Series Analysis
- Analyzed sales trends over time  
- Identified key patterns and growth trends  
- Compared performance across:
  - categories  
  - regions  
  - countries  

---

### 9. Weekly Patterns
- Analyzed sales by day of the week  
- Identified potential seasonality in product demand  


---

## :red_circle: Key Insights

- Weekend shopping dominates overall demand, with the highest sales observed on Saturday and Sunday.  
  However, some product categories show different weekly patterns:  
  - Office Supplies and Cosmetics peak on Fridays  
  - Personal Care and Clothes peak on Thursdays  
  - Snacks, Meat, and Household products peak on Mondays  

- Several product categories demonstrate clear seasonality, especially Cosmetics, Fruits, Household, and Clothes, while others maintain stable demand throughout the week.

- Europe is the primary market, generating the vast majority of sales and profit (≈95%).  
  Asia shows fluctuating demand, while other regions have minimal contribution.

- Sales trends indicate a decline toward the end of the observed period (2010–2017), following patterns seen in previous years.

- No meaningful relationship was found between profit and delivery time  
  (correlation coefficient ≈ 0.06), indicating that shipping speed does not significantly impact profitability.

- Average delivery time varies slightly across categories and countries,  
  but differences are not large enough to affect overall business performance.

- Online and offline sales channels show similar volumes,  
  with a slight preference for online purchases, especially for smaller order sizes. 

---

## :red_circle: Business Recommendations

- Expand into new markets beyond Europe to reduce dependency on a single region and increase revenue potential.

- Optimize pricing and promotional strategies for seasonal products,  
  introducing discounts on low-demand days to balance sales and reduce operational peaks.

- Focus on increasing sales of high-profit product categories  
  (such as Household, Cosmetics, Meat, and Baby Food), even if they are not the highest in volume.

- Maintain current logistics strategy, as delivery time does not significantly impact profit.

- Investigate declining sales trends and adjust marketing or product strategies to stabilize long-term performance.

---
## :red_circle: Tools Used
- Python (Pandas, NumPy)  
- Data visualization (Matplotlib / Seaborn)  
- Google Colab
  
---

## :red_circle: Project File
- `Exploratory_data_analysis_for_online_store.ipynb` — full analysis with code, visualizations, and explanations  

