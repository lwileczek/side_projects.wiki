## Resources

There are three main approaches to validating clusters for an unsupervised clustering method.

  - Internal Cluster Validation: Focusing on what's inside a give cluster and trying to make it the most similar while other clusters are different. Making each cluster distinct from another, or looking at the density of a cluster.  
  - External Clustering Validation: Using an outside resource to help tune the model. Perhaps you have a few labels on a training set or a previous model, some knowledge of how many clusters there should be. 
  - Relative Cluster Validation: Evaluating the clustering structure by varying different parameter values for the same algorithm (e.g.,: varying the number of clusters k). It’s generally used for determining the optimal number of clusters.

### General Clustering Validation Notes: 
  - [Data Novia](https://www.datanovia.com/en/lessons/cluster-validation-statistics-must-know-methods/)
  - [Statistical tools for high-throughput data analysis](http://www.sthda.com/english/wiki/wiki.php?id_contents=7952)
  - [In Depth Paper](https://web.itu.edu.tr/sgunduz/courses/verimaden/paper/validity_survey.pdf)


### Density Based Clustering:
  - [Density-Based Clustering Validation](http://www.dbs.ifi.lmu.de/~zimek/publications/SDM2014/DBCV.pdf)
  - [Tuning DBSCAN](https://www.datanovia.com/en/lessons/dbscan-density-based-clustering-essentials/#method-for-determining-the-optimal-eps-value)
