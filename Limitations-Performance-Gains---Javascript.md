
Map-Reduce (More flexible)
a.	Limitations
i.	Result size restrictions
1.	If aggregate command returns a single document that contains the complete result set, the command will produce an error if the result set exceeds the BSON Document Size limit (16MB)
ii.	Can only execute one JS function one at a time
b.	Performance Gains
i.	Can process large data sets
ii.	Contains several output options (replace, reduce, inline, etc.)
iii.	Can be used for incremental aggregation over large collections
iv.	Provide some flexibility that is not presently available in aggregation pipeline
1.	Returns results as a document or may write the results to collection
2.	Input/output collections can be sharded
v.	Output of reduce function can pass through a finalized function which condenses or processes the results of the aggregation
vi.	Operations can handle complex aggregation tasks (incremental) 
Aggregation (Faster and Easier)
a.	Limitations
i.	Memory restrictions
1.	Pipeline stages have a limit of 100MB of RAM, if exceeds, will produce an error
ii.	Results are returned inline, thus limited to 16MB of document size by server
iii.	Does  not support many output options (while Map-Reduce can)
iv.	Cannot write custom functions (limited to operators and expressions supported by this framework)
b.	Performance Gains
i.	Provides better performance and more coherent interface 
1.	Has an internal optimization phase that provides improved performance for certain sequence operators
a.	Aggregation pipeline can determine if it requires only a subset of the fields in the documents to obtain the results
b.	Thus, it will only use those required fields, reducing the amount of data passing through the pipeline
