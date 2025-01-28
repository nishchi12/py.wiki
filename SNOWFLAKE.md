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