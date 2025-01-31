### LOADING DATA:

* COUNTINUOUS LOADING 
* BULK LOADING

### COUNTINUOUS LOADING: (SNOWPIPE)

Uses computing power need warehouse

### BULK LOADING:

Uses serverless 


More about snowflake:

performance optimization: We dont have to Add indices, primary keys, create table partitions, analyze the query execution table plan and remove unnecessary full table scans. Its taken care of by the snowflake software

## Performance aspects:

Dedicated virtual warehouses : to accommodate separate workloads

Scaling up : For known patterns of high work load

scaling out: same size multi clusters. dynamically scaling

maxing cache usage: auto caching can be max

cluster keys: for large tables


How to load to external stage like AWS,GCP,Azure

Using storage integration object we will integrate from snowflake side by writing a code which holds stage type, role and path details

We have to trust this connection from aws side by editing policy


### SEMI STRUCTURED DATA:

## Parquet

* Parquet is a columnar storage file format that is used for efficiently storing and managing large datasets, particularly when dealing with semi-structured or structured data. Parquet is one of the most popular formats for big data processing because it is optimized for both storage and query performance.


