# Saas_Businesses_Clustering

The dataset used was obtained from Kaggle (and originally scraped from acquire.com) and contains information related to SaaS businesses.

The goal of this project was to apply clustering models to the data to perform potential groupings of the businesses. 
Clustering was performed on this real-life dataset with no ground truth, and was thus a very exploratory task. 3 models were evaluated: KMeans, DBSCAN and agglomerative clustering. DBSCAN did not perform well because it identified the majority of points as noise, DBSCAN struggles with clusters having various density. KMeans and AgglomerativeClustering performed well leading to different clusters with a balanced number of datapoints. 
With no ground truth, the performance of the clustering model is hard to assess, silhouette scores have been calculated and a score of 0.4 obtained with KMeans is usual for real-world data.
