# Customer Segmentation Project Summary
## Problem & Solution Summary:

The objective of this project is to help an e-commerce business understand its customer base and optimize its marketing strategies. This was achieved by conducting a customer segmentation analysis using transactional data. The solution involved applying the RFM (Recency, Frequency, Monetary) methodology and a K-Means clustering algorithm to group customers into meaningful and actionable segments. This allows the business to design personalized and more effective marketing campaigns.

## Methodology:

The project's methodology is based on two main pillars:

**RFM Analysis:** Three key metrics were calculated for each customer from their purchase data:

  1. Recency (R): The number of days that have passed since the customer's last purchase. A low value indicates a customer who purchased recently.

  2. Frequency (F): The total number of purchases made by the customer. A high frequency indicates a loyal and engaged customer.

  3. Monetary (M): The customer's total spending. A high value indicates a customer who contributes a higher revenue.

**K-Means Clustering:** Once the RFM metrics were calculated and scaled, the unsupervised K-Means clustering algorithm was used. The Elbow Method was employed to determine that the optimal number of segments (clusters) was 4, ensuring the segmentation was meaningful and data-driven.

## Customer Segments and Their Meaning:

The analysis revealed four distinct customer segments with unique behavioral profiles, each with clear implications for the business:

1. **VIP Customers:** This is the most valuable group. They have the lowest recency (they bought most recently), the highest frequency, and the highest monetary value. They are the most loyal and profitable customers, the foundation of the company's success.

2. **Regular Customers:** This is a very solid and numerous segment. They have medium-to-high values in all RFM metrics, indicating they purchase regularly and contribute significantly to revenue. They are the core of the customer base.

3. **Potential Customers:** This group has low recency values, meaning they have purchased recently. However, their frequency and monetary value are low. They are new customers or ones who have made a single purchase but have high growth potential if their loyalty is nurtured.

4. **Lost Customers:** This segment represents customers who haven't bought in a long time. Their recency is very high, and their frequency and monetary metrics are the lowest. This is a group at high risk of churning that needs immediate attention for reactivation.

##Conclusions and Business Impact:

This analysis provides a strategic roadmap for business growth. Segmentation allows the company to move from a general marketing strategy to a targeted and highly personalized one:

* For VIP Customers: The strategy should focus on retention and reward. They can be offered exclusive loyalty programs or early access to new products to keep them happy and engaged.

* For Regular Customers: The goal is to maintain their engagement and encourage growth in their spending. Personalized product recommendations and cross-selling offers are very effective for this group.

* For Potential Customers: The priority is to convert them into loyal customers. Sending welcome emails or discount codes for their next purchase can incentivize them to return.

* For Lost Customers: The focus is on reactivation. Specific campaigns with limited-time discounts or surveys to understand their reason for leaving can be a good starting point.

##Instructions to Reproduce the Analysis:

1. Load the Dataset: Load the data.csv file into a pandas DataFrame

2. Data Cleaning: Remove rows with null values, especially in CustomerID, and filter out transactions with negative quantities or prices.

3. Data Preparation: Convert the InvoiceDate column to datetime data type to perform time-based calculations.

4. RFM Calculation:

* Recency: Calculate the difference in days between each purchase date and a reference date (the most recent date in the dataset).

* Frequency: Count the number of unique invoices for each customer.

* Monetary: Sum the TotalValue column for each customer.

5. Preprocessing for K-Means: Scale the RFM variables using StandardScaler to ensure they all have the same weight in the model.

6. Modeling: Apply K-Means with n_clusters=4, using the Elbow Method to justify this choice.

7. Cluster Analysis: Assign the cluster labels to the customers and analyze the profile of each segment (averages of Recency, Frequency, Monetary) to give them a descriptive name (VIP Customers, Regular Customer, Potential Customer, Lost Customers).

8. Visualization: Create bar plots, box plots, and a radar chart to visualize and compare the characteristics of each segment.
