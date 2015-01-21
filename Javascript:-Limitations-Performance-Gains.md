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
## Performance Gains