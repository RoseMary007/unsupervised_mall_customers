# Mall Customer Segmentation using K-Means Clustering

**Name:** Rose Mary Joe  
**MUID:** rosemaryjoe@mulearn

---

# 📌 Project Overview

This project applies **Unsupervised Machine Learning** techniques to segment mall customers into meaningful groups based on their demographic and spending characteristics. The primary objective is to identify hidden customer patterns using **K-Means Clustering** and visualize the generated clusters using **Principal Component Analysis (PCA)**.

Customer segmentation helps businesses understand different customer behaviors and develop targeted marketing strategies to improve customer satisfaction and maximize revenue.

---

# 🎯 Objectives

- Explore and preprocess the customer dataset.
- Handle missing values and duplicate records.
- Encode categorical features.
- Apply feature scaling.
- Determine the optimal number of clusters using the Elbow Method.
- Build a K-Means clustering model.
- Assign customers to clusters.
- Apply PCA for dimensionality reduction.
- Visualize customer segments.
- Generate business insights and marketing strategies.

---

# 📂 Dataset

**Dataset:** Mall Customer Segmentation Dataset

### Features

- CustomerID
- Gender
- Age
- Annual Income (k$)
- Spending Score (1–100)

---

# 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

---

# ⚙️ Project Workflow

## 1. Data Preprocessing

- Loaded the dataset.
- Checked data types and dataset structure.
- Verified missing values.
- Removed duplicate records.
- Encoded the **Gender** column using Label Encoding.
- Removed **CustomerID** since it is only an identifier.
- Standardized all features using **StandardScaler**.

## 2. Feature Scaling

Feature scaling was performed because K-Means clustering is based on Euclidean distance. Scaling ensures that all features contribute equally during clustering and prevents features with larger numerical values from dominating the model.

## 3. Elbow Method

The Elbow Method was used to identify the optimal number of clusters by plotting the Within-Cluster Sum of Squares (WCSS) against different values of K.

The optimal number of clusters selected was **5**.

## 4. K-Means Clustering

A K-Means model was trained using the scaled dataset.

Each customer was assigned to one of five customer segments based on similarities in age, income, and spending behavior.

## 5. Principal Component Analysis (PCA)

PCA was applied to reduce the dataset into two principal components for visualization.

The explained variance ratio was calculated, and the customer segments were visualized in a two-dimensional scatter plot.

---

# 📊 Results

- Successfully segmented customers into **five distinct groups**.
- PCA effectively reduced the dimensionality while preserving most of the important information.
- Customer segments were clearly visualized using a scatter plot.

---

# 📈 Business Insights

- Customers were successfully divided into five meaningful segments.
- High-income customers with high spending behavior represent the most valuable customer group.
- Some customers have high annual income but low spending scores, indicating opportunities for targeted promotions.
- Budget-conscious customers spend less despite having moderate income.
- Younger customers generally exhibit higher spending behavior than older customers.
- Customer segmentation enables businesses to personalize services and improve customer retention.

---

# 💼 Marketing Strategies

### Premium Customers
- Offer exclusive memberships and VIP rewards.
- Launch premium products and personalized services.
- Provide loyalty benefits for repeat purchases.

### Young Spenders
- Promote products through social media campaigns.
- Introduce trendy products and limited-time offers.
- Offer student discounts and referral rewards.

### Budget Customers
- Provide discount coupons and cashback offers.
- Create affordable product bundles.
- Promote value-for-money products.

### Careful Customers
- Send personalized product recommendations.
- Encourage purchases through loyalty points.
- Offer seasonal promotions and targeted emails.

### Average Customers
- Increase engagement through referral programs.
- Introduce seasonal discounts.
- Encourage repeat purchases with reward programs.

---

# 📌 Key Observations

- Feature scaling significantly improved clustering performance.
- The Elbow Method helped determine the optimal number of clusters.
- PCA simplified visualization while retaining important information.
- Customer segments showed distinct differences in age, income, and spending behavior.

---

# ✅ Conclusion

This project demonstrates the effectiveness of **K-Means Clustering** in discovering hidden customer segments. By combining clustering with **Principal Component Analysis (PCA)**, customer groups can be visualized and interpreted more effectively.

The generated customer segments provide valuable insights that can help businesses create personalized marketing campaigns, improve customer satisfaction, increase customer retention, and maximize revenue.

---

# 📚 Libraries Used

- pandas
- numpy
- matplotlib
- seaborn
- scikit-learn

---

# 🚀 Future Improvements

- Compare K-Means with Hierarchical Clustering and DBSCAN.
- Evaluate clustering quality using the Silhouette Score.
- Build an interactive dashboard for customer segmentation.
- Apply the model to larger real-world retail datasets.