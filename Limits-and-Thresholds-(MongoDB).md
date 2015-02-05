Listed below is a high-level overview of some of the limitations of MongoDB. For more detailed information, please go to the “MongoDB Limitations and Thresholds” website [Limitations of MongoDB] (http://docs.mongodb.org/manual/reference/limits/)

# BSON Documents
* Maximum document size is 16 megabytes
* No more than 100 levels of nesting 

# Namespaces
* Maximum namespace length is 123 bytes (including database and collection name)
* Maximum namespace size is 2047 megabytes (default file size is 16 megabytes and can be configured using the nsSize option)

# Indexes
* Total index size limit is 1024 bytes 
* Collections can have up to 64 indexes
* Index names cannot have more than 128 characters (including namespace and dot separators i.e. <database name>.<collection name>.$<index name>)
* Compound indexes cannot have more than 31 fields 

# Data
* There is no maximum number of documents unless you specify a number in a capped collection (in which case the limit is 232 documents)
## Single mongod instance memory limitations by operating system
### Linux 64 terabytes (journaled)
### Linux 128 terabytes (not journaled)
### Windows server 2012 R2 and Windows 8.1 64 terabytes (journaled)
### Windows 128 terabytes (not journaled)
### Windows (otherwise) 4 terabytes (journaled)
### Windows (otherwise) 8 terabytes (not journaled)

# Replica Sets
* The maximum number of members in a Replica set is 12
* Only 7 members can have a vote at any given time
* The default oplog size limit is 50 gigabytes 

# Sharded Clusters
* The maximum shard key size is 512 bytes
* A shard key cannot be changed after sharding the collection
* An index that specifies a multikey index, a text index or a geospatial index on the shard key fields cannot be a shard key index 
* Shard keys with monotonically increasing and decreasing keys can influence insert throughput for clusters with high insert volumes
** However, the cluster can direct insert operations only to a single shard, which creates an insert throughput bottleneck, at any moment
* Once a document is inserted into a sharded collection, document’s value for the field or fields that comprise the shard key cannot be changed (shard key value is immutable)

# Operations
* Sorted results on field without an index will only be returned if the documents in the sort operation (plus a small overhead) are less than 32 megabytes
* Pipeline stages have a limit of 100 megabytes of RAM
* Write commands are limited to 1000 operations
** Bulk() operations do not have the same limit
* 2d Geospatial queries cannot use the $or operator
* GeoJSON geometries must have an area less than the area of a single hemisphere for $geoIntersects or $geoWithin queries
** However, MongoDB makes no guarantees as to which geometry (the specified geometry or the complementary) it uses for geometries equal to a single hemisphere

# Naming Restrictions
* Database names are not case sensitive, cannot contain the null character, and must be less than 64 characters 
* On Windows, database names should not include the following characters: /\. "*<>:|?
* On Unix and Linux systems, database names should not include the following characters: /\. " 
* Collection names should begin with an underscore or letter character but cannot contain the $, be an empty string (i.e. ""), contain the null character, or begin with the system prefix
* Field names cannot contain periods (i.e.  .) or null characters, and cannot start with a dollar sign (i.e.  $)







