# 📊 Customer Segmentation using K-Means Clustering

## 📌 Project Overview

Customer segmentation is a crucial strategy in retail analytics. This project applies the **K-Means clustering algorithm** to group customers of a retail store based on their purchasing behavior.

By analyzing features such as annual income, total purchase amount, purchase frequency, and average basket value, customers are segmented into meaningful groups to help businesses design targeted marketing strategies.

---

## 🎯 Objective

The main objective of this project is to:

* Segment customers based on purchase history
* Identify high-value and low-value customer groups
* Provide actionable business insights
* Improve marketing and customer retention strategies

---

## 🧠 Why K-Means?

K-Means is an unsupervised machine learning algorithm that:

* Groups similar data points using Euclidean distance
* Minimizes within-cluster variance (inertia)
* Works effectively with numerical datasets
* Is computationally efficient and easy to interpret

Since the dataset does not contain labeled categories, clustering is the appropriate approach.

---

## 📂 Dataset Description

The dataset contains 50 customers with the following features:

* **CustomerID** – Unique customer identifier
* **Age** – Age of the customer
* **AnnualIncome** – Yearly income of the customer
* **TotalPurchase** – Total amount spent
* **PurchaseFrequency** – Number of purchases made
* **AvgBasketValue** – Average value per purchase

Note: CustomerID was removed during clustering as it does not influence customer behavior.

---

## ⚙️ Technologies Used

* Python
* Google Colab
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn

---

## 🔍 Methodology

### 1️⃣ Data Preprocessing

* Removed non-numeric columns
* Scaled features using StandardScaler

### 2️⃣ Optimal Cluster Selection

* Used the Elbow Method to determine the optimal number of clusters

### 3️⃣ Model Implementation

* Applied K-Means clustering
* Assigned cluster labels to each customer

### 4️⃣ Model Evaluation

* Calculated Silhouette Score
* Compared clustering performance

### 5️⃣ Visualization

* Scatter plots
* Box plots
* PCA visualization
* Correlation heatmap

---

## 📈 Results

The customers were segmented into three distinct clusters:

* **High-Value Customers** – High income, high spending, frequent buyers
* **Regular Customers** – Moderate income and spending
* **Budget Customers** – Lower income and low purchase frequency

The Silhouette Score confirmed that the clustering structure is meaningful.

---

## 💼 Business Insights

* High-value customers should be targeted with loyalty programs and premium services.
* Budget customers respond better to discounts and promotional offers.
* Regular customers can be encouraged to increase purchase frequency through personalized recommendations.

---

## 🏁 Conclusion

K-Means clustering successfully identified distinct customer segments based on purchasing behavior. These insights can help retail businesses optimize marketing campaigns, improve customer retention, and increase profitability.

---

## 📌 Future Improvements

* Increase dataset size for stronger clustering patterns
* Apply advanced clustering techniques (DBSCAN, Hierarchical Clustering)
* Integrate real-time customer data
* Build a dashboard for visualization

---

## 👩‍💻 Author

Project developed as part of a Machine Learning task using Google Colab.

---


