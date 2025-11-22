# Customer-Segmentation-using-Clustering
An end-to-end unsupervised learning project segmenting customers based on demographic and behavioral attributes to enable targeted marketing, personalized offerings, and improved business strategy.

# Objective
The goal is to systematically segment customers using their demographic (e.g. age, gender, income) and behavioral (e.g. spending score, purchase frequency, membership level) data.​
This helps businesses identify distinct customer groups and tailor campaigns to specific segments for higher engagement.

# Dataset
Source: 500k-record CSV file (customer_dataset_500k.csv)​
Features include: Customer_ID, Gender, Age, Annual_Income, Spending_Score, Purchase_Frequency, Region, Membership_Level
Size and scale allow deep segmentation analysis and robust results

# Methodology
# Preprocessing
- Handled missing values, encoded categorical variables (e.g., Gender and Membership_Level), and scaled numeric features (StandardScaler, MinMaxScaler).​
# Dimensionality Reduction
- Used Principal Component Analysis (PCA) to reduce dataset complexity and visualize clustering results.​
# Clustering
- Applied KMeans and other clustering algorithms to group customers by similar traits and behaviors.​
- Validated clusters using metrics like inertia, silhouette score, and visual cluster separation in PCA space.

# Key Steps
# Exploratory Data Analysis
- Analyzed distribution, summary statistics, and relationships between age, income, spending score, frequency, and regional patterns.​

# Feature Engineering
- Created new features for more informative clustering, such as normalized spending/frequency.​

# Model Building
- Implemented KMeans, analyzed optimal cluster numbers via Elbow method and silhouette analysis, and assigned cluster labels to all customers.​
- Clusters visualized using PCA-reduced dimensions and profile summaries.​

# Results
- Successfully segmented customers into distinct groups (e.g., high income/high spenders, frequent buyers, budget shoppers, loyalty members).​
- Provided clear cluster profiles for actionable, targeted business interventions and personalized strategies.

