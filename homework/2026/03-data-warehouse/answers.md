# Module 3 Homework Answers: Data Warehousing & BigQuery

## Question 1. Counting records
**Answer:** 85,431,289

## Question 2. Data read estimation
**Answer:** 18.82 MB for the External Table and 47.60 MB for the Materialized Table

## Question 3. Understanding columnar storage
**Answer:** BigQuery is a columnar database, and it only scans the specific columns requested in the query. Querying two columns (PULocationID, DOLocationID) requires reading more data than querying one column (PULocationID), leading to a higher estimated number of bytes processed.

## Question 4. Counting zero fare trips
**Answer:** 8,333

## Question 5. Partitioning and clustering
**Answer:** Partition by tpep_dropoff_datetime and Cluster on VendorID

## Question 6. Partition benefits
**Answer:** 310.31 MB for non-partitioned table and 285.64 MB for the partitioned table

## Question 7. External table storage
**Answer:** GCP Bucket

## Question 8. Clustering best practices
**Answer:** False - Not best practice unless the data is so huge (at least 100GB); otherwise, it increases overhead.

## Question 9. Understanding table scans
**Answer:** Zero bytes. BigQuery optimizes data fetch by not needing to scan data when using COUNT(*).
