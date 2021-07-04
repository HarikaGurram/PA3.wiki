# Python Assignment: 3
## Name:
Sai Kumar Gorre

## Student ID:
16306082

# Lesson Overview:

In this lesson we will review regression techniques and we will focus on clustering techniques
Clustering using K-Means and Dimension reduction using PCA.

Regression techniques
a. Linear Regression
b. Multiple Regression

# Programming Elements:

Linear Regression, Data Analysis, K-Means Clustering and Data Analysis

# In Class Programming (ICP): Part 1 - Task1

**1.Delete all the outlier data for the GarageArea field (for the same data set in the use case: House Prices). for this task you need to plot GaurageArea field and SalePrice in scatter plot, then check which numbers are**
**anomalies.**

**2. Evaluate the model using MAE, MSE, RMSE and R2 score.**

**3. Plot the regression line**

* In this program, first we read the data set with the pandas library and use the matplotlib to display the scatter plot for data with GarageArea on X axis and SalePrice on Y axis.
* Then we find the z-score, which is the signed fractional number of standard deviations by which the value of an observation or data point is above the mean value of what is being observed or measured.
* Using this score, we filter the standard data from the train data and plot it on the scatter graph with Green.
* So, all the red plots are the outlier data.

![](https://github.com/HarikaGurram/PA3/blob/main/Documentation/outlier1%20a.PNG)


![](https://github.com/HarikaGurram/PA3/blob/main/Documentation/outlier1%20b.PNG)


![](https://github.com/HarikaGurram/PA3/blob/main/Documentation/outlier2.3%20a.PNG)


![](https://github.com/HarikaGurram/PA3/blob/main/Documentation/outlier2.3%20b.PNG)


### **2. Create Multiple Regression for the “Restaurant Revenue Prediction” dataset.**


* In this program, we firstly read the dataset using pandas and then drop all the null values or the missing values in dataset.
* We then find the top 5 correlated features on which the target feature depends using the .corr() function.
* Then we build a and train linear regression model and split the data set to train and test using the fit and train_test_split functions.
* Once the model is trained, we make predictions using the predict method on the model.
* Then we evaluate the model by calculating the R^2, MSE, MAE and RMSE(Root mean square error) values.

![](https://github.com/HarikaGurram/PA3/blob/main/Documentation/rest%202%20a.PNG)

![](https://github.com/HarikaGurram/PA3/blob/main/Documentation/rest%202%20b.PNG)

**3. Find top 5 most correlated features to the target label(revenue) and then build a model on top of those 5**
**features. Evaluate the model using MAE, MSE, RMSE and R2 score and then compare the result with the RMSE and**
**R2 you achieved in question**

![](https://github.com/HarikaGurram/PA3/blob/main/Documentation/rest%203%20a.PNG)

![](https://github.com/HarikaGurram/PA3/blob/main/Documentation/rest%203%20b.PNG)

# In Class Programming (ICP): Part 2

**1. Apply K means clustering to credit card dataset: CC.csv**
**• Remove any null values by the mean.**
**• Use the elbow method to find a good number of clusters with the K-Means algorithm**
**• Calculate the silhouette score for the above clustering.**

**2. Try feature scaling and then apply K-Means on the scaled features. Did that improve the Silhouette score? If**
**yes, can you justify why.**

**3. Apply PCA on the same dataset. Apply K-Means algorithm on the PCA result and report your observation if**
**the silhouette score improved or not?**

* For this program, we first the read the data using pandas library and then count the values of the tenure column to find the number of clusters from the dataset.

* The code also finds the nulls in the dataset and counts the null values.

* From the above output we can see that 'MINIMUNM_PAYMENTS' and 'CREDIT_LIMIT' columns have null values. So we replace the values with mean using the .mean() function. Next we split the data to get x and we display the null value count again just see that the values have been replaced.

* The Elbow method is used for calculating the optimal number of clusters with KMeams Algorithm. It takes a list and in the range of clusters from 1 to 10 , it applies KMean for every iteration. When KMeans is applied to all the clusters, the mean is appended to the list. From the obtained mean a optimal cluster is found for the later steps

* From the graph, we can see that k=3 is optimal. So we then apply Kmeans by taking k=3, train the model with 3 clusters, predict the cluster for each data point and finally calculate the Silhouette score.The score will help in deducing the mean distance between a sample and all other points in the same class and the next cluster. Next we apply standardisation by scaling to the dataset so as to assign equal priority to the variables and again find the Silhouette score after scaling. We can see that score has improved after standardization.

* Next we apply PCA (Principle Component Analysis) to the scaled data which is an orthogonal transformation that reduces from 18 to 3 dimensions.

* Now we perform Kmeans on the PCA data and find the Silhouette score. We plot the graph for Scaling+PCA+Kmeans clustering. When compare we see observe that the score decreases


![](https://github.com/HarikaGurram/PA3/blob/main/Documentation/Task2%20a.PNG)

![](https://github.com/HarikaGurram/PA3/blob/main/Documentation/Task2%20b.PNG)

![](https://github.com/HarikaGurram/PA3/blob/main/Documentation/Task2%20c.PNG)

![](https://github.com/HarikaGurram/PA3/blob/main/Documentation/Task2%20d.PNG)


