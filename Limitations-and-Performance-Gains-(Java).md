The Limitations and Performance Gains for the MongoDB Java Driver are very similar to the Limitations and Performance Gains for JavaScript (see [Limitations and Performance Gains (Javascript)](https://github.com/jlgrock/snp-prototype/wiki/Limitations-and-Performance-Gains-(Javascript)).

# Map-Reduce

## Limitations
* Map-reduce operations cannot access certain global functions or properties, such as db (as of MongoDB 2.4)

## Performance Gains
* Can perform grouping operations, complex aggregation tasks, and incremental aggregation on continuous growing datasets
* Offers flexibility to aggregation logic through custom functions 
* Sharding is available 
* Results can be returned as inline, new collection, merge, replace, or reduce

# Aggregation

## Limitations
* Flexibility is limited to the aggregation pipeline operators and expressions
* If the output result is returned inline as a document containing the result set, the maximum BSON document size is 16 megabytes
* If a pipeline stage exceeds 100 megabytes of RAM, MongoDB will produce an error

## Performance Gains
* Pipeline operators can be repeated as needed
* Pipeline operators don’t need to produce one output document for every input document
* Can generate new documents
* Can filter out documents
* Can use the $project pipeline operator to add computed fields, create new virtual sub-objects, and extract sub-fields into the top-level of results 
* The Java driver provides a new method, DBCollection.aggregate(), which can be used to create aggregation tasks
* Sharding is available
* Results can be returned as inline as a document that contains the result set or as a cursor to the result set

# Find()

## Limitations
* The batch size of the query results will not exceed 16MB
* Most queries will return the 101 documents for the first batch (or enough to exceed 1MB). Subsequent batch size is 4MB
* The server must load all the documents in memory to perform a sort on queries with a sort operation without an index

## Performance Gains