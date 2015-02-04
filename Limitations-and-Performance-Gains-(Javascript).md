# Map-Reduce

## Limitations
- Result size restrictions (i.e. If aggregate command returns a single document that contains the complete result set, the command will produce an error if the result set exceeds the BSON Document Size limit (16MB).)
- Can only execute one JavaScript function at a time

## Performance Gains
- Can process large data sets
- Contains several output options (replace, reduce, inline, etc.)
- Can be used for incremental aggregation over large collections
- Provide some flexibility that is not presently available in aggregation pipeline (1. Returns results as a document or may write the results to a collection, 2. Input/output collections can be sharded) 
- Output of reduce function can pass through a finalized function which condenses or processes the results of the aggregation
- Operations can handle complex aggregation tasks (incremental) 



# Aggregation

## Limitations
- Memory restrictions (i.e. Pipeline stages have a limit of 100MB of RAM, if exceeds, will produce an error)
- Results are returned inline, thus limited to 16MB of document size by server
- Does  not support many output options (while Map-Reduce can)
- Cannot write custom functions (limited to operators and expressions supported by this framework)

## Performance Gains
- Provides better performance and more coherent interface (i.e. Has an internal optimization phase that provides improved performance for certain sequence operators)
- Can determine if it requires only a subset of the fields in the documents to obtain the results (Thus, it will only use those required fields, reducing the amount of data passing through the pipeline)


#find()

## Limitations
- Batch size limitations (i.e. Query results in batches, which cannot exceed the maximum BSON document size, 16MB)
- Server will load all documents in memory, if a sort operation is done without index


## Performance Gains
