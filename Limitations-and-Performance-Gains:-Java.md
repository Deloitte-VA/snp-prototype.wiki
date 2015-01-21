# Map-Reduce

## Limitations
* Map-reduce operations cannot access certain global functions or properties, such as db (as of MongoDB 2.4)

## Performance Gains
* Can perform grouping operations, complex aggregation tasks, and incremental aggregation on continuous growing datasets
* Offers flexibility to aggregation logic through custom functions 
* Sharding is available 

# Aggregation

## Limitations
* Flexibility is limited to the aggregation pipeline operators and expressions
* If the output result is returned inline as a document containing the result set, the maximum BSON document size is 16 megabytes
* If a pipeline stage exceeds 100 megabytes of RAM, MongoDB will produce an error

## Performance Gains
* Pipeline operators can be repeated as needed
* They don’t need to produce one output document for every input document
* Can generate new documents
* Can filter out documents
* Can use the $project pipeline operator to add computed fields, create new virtual sub-objects, and extract sub-fields into the top-level of results 
* The Java driver provides a new method, DBCollection.aggregate(), which can be used to create aggregation tasks
* Sharding is available

# Find()

## Limitations

## Performance Gains
* Not limited to 16MB (Find operations output return as a DBCursor not a BSON document)