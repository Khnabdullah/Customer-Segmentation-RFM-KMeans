Dataset Link - https://drive.google.com/file/d/1nCwyLb5mTuouiigvi6sbNBT91W3MLUtF/view?usp=sharing

# Customer-Segmentation-RFM-KMeans
Customer segmentation on online retail transactions using RFM analysis and K-Means clustering.

## About the Project
This project analyzes online retail transaction data to group customers into distinct segments based on their buying behavior.

## What We Used
- **Language & Libraries:** Python, NumPy, Pandas, Matplotlib, Seaborn, Scikit-Learn, Yellowbrick
- **Dataset:** Online Retail dataset (`Online Retail.csv`)

## Techniques Used
- **Data Cleaning:** Removing duplicates, missing values, cancelled orders, and zero-price records
- **Feature Engineering:** Extracting date/time features, time-of-day buckets, and total order amount (`TotalAmount`)
- **Exploratory Data Analysis (EDA):** Frequency counts, bar/count plots, distribution plots, and log transformation (`np.log1p`)
- **RFM Modeling:** Computing Recency, Frequency, and Monetary metrics, log scaling, and `StandardScaler`
- **Clustering & Evaluation:** Elbow method, Silhouette score, K-Means clustering (`k = 3`), and RFM quantile scoring[cite: 150, 151, 153]
