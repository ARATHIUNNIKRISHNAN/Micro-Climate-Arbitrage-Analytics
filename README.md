# AtmoSync: Micro-Climate Arbitrage Analytics

## Project Overview
AtmoSync is a data analytics project focused on monitoring avocado supply chain conditions and identifying potential spoilage risks during transportation.

The project analyzes environmental and transportation data such as temperature, humidity, vibration, shipment quantity, and transportation distance to understand their impact on avocado quality and supply chain efficiency.

## Objectives
- Analyze avocado supply chain data.
- Identify missing and inconsistent data.
- Monitor temperature, humidity, and vibration conditions.
- Calculate container health scores.
- Identify shipments with higher spoilage risk.
- Compare primary and secondary transportation routes.
- Support better supply chain decision-making.

## Dataset Description
The dataset contains 2,000 records and 13 original columns.

Important features include:
- Container_ID
- Event_Timestamp
- Origin_Location
- Quantity_KG
- Distance_Primary_KM
- Distance_Secondary_KM
- Temperature_C
- Humidity_Percent
- Vibration_G
- Market_Price_INR_KG
- Spoilage_Risk_Percent

## Technologies Used
- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- GitHub

## Project Workflow

### 1. Data Loading
Imported the avocado supply chain dataset using Pandas.

### 2. Data Cleaning
- Identified missing values.
- Handled missing numerical and categorical values.
- Checked duplicate records.
- Converted timestamp and numerical columns into appropriate data types.

### 3. Feature Engineering
Created additional features:
- Date and Time
- Temperature Level
- Humidity Category
- Vibration Category
- Container Health Score
- Risk Category

### 4. Exploratory Data Analysis
Analyzed sensor readings, spoilage risk, and transportation information.

### 5. Data Visualization
Used Matplotlib to visualize temperature, humidity, spoilage risk, and other important patterns.

### 6. Route Analysis
Compared primary and secondary transportation distances for high-risk shipment records.

## Project Files
- `AtmoSync_Avocado_Supply_Chain.csv` – Original dataset
- `AtmoSync_Avocado_Supply_Chain_Cleaned.csv` – Cleaned dataset
- `AtmoSync_Avocado_Supply_Chain_Corrected.ipynb` – Corrected Jupyter Notebook

## Expected Benefits
- Better understanding of supply chain conditions.
- Early identification of potential spoilage risks.
- Improved shipment monitoring.
- Better transportation route comparison.
- Data-driven decision-making.

## Project Limitations
- The current analysis uses a static dataset.
- Real-time IoT data integration is not yet implemented.
- Actual market arbitrage profit cannot be calculated without separate primary and secondary market prices and transportation costs.

## Conclusion
AtmoSync aims to improve avocado supply chain monitoring through data analytics. By analyzing environmental conditions, shipment information, and spoilage risk, the project provides insights that can support better transportation and supply chain decisions.

---
**Project Domain:** Data Analytics  
**Project:** AtmoSync – Micro-Climate Arbitrage Analytics
