Customer Profit Analysis Project
📖 Overview

The Customer Profit Analysis Project analyzes customer profitability using Python, MySQL, and Power BI.
It focuses on cleaning raw telecom data, transforming it into structured insights, and visualizing key metrics like Revenue, Profit, Return on Investment (ROI), and Month-over-Month (MoM) Growth.

🏗️ Project Structure
Customer_ProfitAnalysis_Project/
│

├── dataset/

  │   └── customer_profitability.csv
│

├── data_cleaning_script/
  │   └── Cleaning.py
│

├── reports/
  │   └── (Power BI reports or visualizations go here)
│

├── testing/
 │   └── testing_script.py
│

└── requirements.txt

⚙️ Installation Guide
Step 1: Clone the Repository
git clone [https://github.com/yourusername/Customer_ProfitAnalysis_Project.git](https://github.com/Nithinln0/Customer_ProfitAnalysis_Project)

cd Customer_ProfitAnalysis_Project

Step 2: Set Up a Virtual Environment
python -m venv venv
venv\Scripts\activate        # Windows
source venv/bin/activate     # macOS/Linux

Step 3: Install Required Packages
pip install -r requirements.txt

🧮 Database Setup (MySQL)
1️⃣ Create Database and Table
CREATE DATABASE customer_profitability_db;
USE customer_profitability_db;

CREATE TABLE customer_profitability (
    Customer_ID INT AUTO_INCREMENT PRIMARY KEY,
    Customer_Name VARCHAR(100),
    Gender VARCHAR(10),
    Age INT,
    City VARCHAR(50),
    Segment VARCHAR(50),
    Plan_Type VARCHAR(50),
    Revenue DECIMAL(10,2),
    Cost DECIMAL(10,2),
    Profit DECIMAL(10,2),
    Rule_Date DATE
);

2️⃣ Load Dataset into MySQL
LOAD DATA INFILE 'C:/path/to/customer_profitability.csv'
INTO TABLE customer_profitability
FIELDS TERMINATED BY ','
LINES TERMINATED BY '\n'
IGNORE 1 ROWS
(Customer_Name, Gender, Age, City, Segment, Plan_Type, Revenue, Cost, Profit, Rule_Date);

🧹 Data Cleaning Script (Python)
File: data_cleaning_script/Cleaning.py

This script:

Connects to MySQL

Cleans, validates, and standardizes data

Removes duplicates and recalculates profit

Uploads cleaned data into customer_profitability_cleaned

Run:
python data_cleaning_script/Cleaning.py


Output:

✅ Original Data Loaded: (1000, 10)
✅ Cleaned Data: (950, 10)
✅ Cleaned data uploaded to 'customer_profitability_cleaned' successfully!

🧪 Testing Script
File: testing/testing_script.py

Verifies:

Data successfully loaded into MySQL

No missing or invalid values

Revenue and Profit distributions

Run:

python testing/testing_script.py

📊 Power BI Report Setup
Step 1: Connect Power BI to MySQL

Use MySQL Database connector.

Enter database name: customer_profitability_db.

Select table: customer_profitability_cleaned.

Step 2: Create a Date Table

To enable Month-over-Month (MoM) or time-based calculations, create a Date Table.

DAX Formula:
DateTable = CALENDAR (DATE(2023,1,1), DATE(2025,12,31))


Add columns:

Year = YEAR(DateTable[Date])
Month = FORMAT(DateTable[Date], "MMMM")
Month Number = MONTH(DateTable[Date])
Quarter = "Q" & FORMAT(DateTable[Date], "Q")
Year-Month = FORMAT(DateTable[Date], "YYYY-MM")


Relate DateTable[Date] with customer_profitability_cleaned[Rule_Date].

📈 DAX Measures Used in Power BI
1️⃣ Total Revenue
Total Revenue = SUM(customer_profitability_cleaned[Revenue])

2️⃣ Total Profit
Total Profit = SUM(customer_profitability_cleaned[Profit])

3️⃣ Total Customers
Total Customers = DISTINCTCOUNT(customer_profitability_cleaned[Customer_ID])

4️⃣ Return on Investment (ROI)
ROI = DIVIDE([Total Profit], SUM(customer_profitability_cleaned[Cost]), 0)

5️⃣ Profit by Region (City)

Use a clustered bar chart:

Axis → City

Values → Total Profit

6️⃣ Profit by Gender

Use a pie chart:

Legend → Gender

Values → Total Profit

7️⃣ Month-over-Month (MoM) Revenue Growth
Revenue Last Month =
CALCULATE([Total Revenue], PREVIOUSMONTH('DateTable'[Date]))

MoM Revenue Growth =
DIVIDE([Total Revenue] - [Revenue Last Month], [Revenue Last Month])

8️⃣ Average Revenue per Customer
Avg Revenue per Customer = DIVIDE([Total Revenue], [Total Customers])

9️⃣ Profit Margin %
Profit Margin % = DIVIDE([Total Profit], [Total Revenue], 0)

🎨 Dashboard Design Tips

Include:

KPI Cards: Total Revenue, Total Profit, ROI, Total Customers

Charts:

Bar chart for Profit by City

Pie chart for Profit by Gender

Line chart for MoM Revenue Growth

Funnel chart for Revenue by Segment

Add Slicers for:

Date

City

Plan Type

Gender

📷 Example Visualizations

(Add your screenshots here)

🧩 Technologies Used

Python (Pandas, SQLAlchemy, MySQL Connector)

MySQL Database

Power BI (DAX & Visualization)

Excel (Initial Data)

🧠 Key Insights

Identifies highly profitable customers and cities

Helps in targeting marketing campaigns

Simplifies ROI tracking and MoM trend analysis

🚀 Future Enhancements

Add machine learning model for customer churn prediction

Enable real-time dashboard updates using Power BI Gateway

Integrate with cloud storage (AWS / Azure)

👨‍💻 Author

Nithin Chowdary
📧 Email:chowdarynithin2003@gmail.com
