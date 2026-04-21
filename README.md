Network Traffic Data Analysis (Python)
Project Description
This project focuses on analyzing network traffic data to understand patterns, relationships, and anomalies between normal and malicious activities. The dataset contains various network flow features such as Flow Duration, Packet Length, Packet Counts, and statistical metrics, along with a Label indicating whether the traffic is Normal or an Attack.

The objective of this project is to perform data understanding, data preparation, data analysis, and data exploration using Python. The analysis helps in identifying key characteristics of network traffic and prepares the dataset for future machine learning models in intrusion detection systems.

The project is developed using Python libraries such as Pandas, NumPy, Matplotlib, Seaborn, and SciPy, demonstrating practical implementation of data analysis techniques including statistical analysis, visualization, correlation analysis, and hypothesis testing.

Objectives
Understand and explore network traffic dataset
Clean and prepare data for analysis
Perform statistical analysis on key features
Identify correlations between variables
Visualize traffic patterns (Normal vs Attack)
Perform hypothesis testing for insights

Technologies Used
Python
Pandas
NumPy
Matplotlib
Seaborn
SciPy

Features Implemented
🔹 Data Understanding
Dataset overview and feature explanation
🔹 Data Preparation
Loaded dataset into Pandas DataFrame
Selected relevant columns
Handled missing values (NaN removal)
Checked and counted duplicate records
Renamed labels:
BENIGN → Normal Traffic
Infiltration → Attack
🔹 Data Analysis
Calculated:
Sum
Mean
Standard Deviation
Skewness
Kurtosis
Generated correlation matrix
Identified top 5 correlated features
🔹 Data Exploration
    Bar chart for Label distribution
    Pie charts for:
Average Flow Duration
Average Packet Length Mean
   Boxplot:
Fwd Packet Length Mean vs Label
   Hypothesis Testing:
Independent t-test for Flow Duration

How to Run the Project
Clone the repository:
git clone https://github.com/your-username/network-traffic-analysis.git
Install required libraries:
pip install pandas numpy matplotlib seaborn scipy
Run the notebook or script:
python main.py

Coursework Information
Module: Smart Data Discovery
Type: Individual Coursework
Focus: Data Analysis using Python
Future Improvements
Apply Machine Learning models (Classification)
Build intrusion detection system
Use real-time network traffic data
Deploy as a web-based dashboard

Sachin Khadka

⭐ Note
