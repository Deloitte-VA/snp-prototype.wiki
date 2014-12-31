First, make sure that your mongoDB is up and running.

Next, connect with the MongoDB client using the command `mongo <ip_address>` (you can find the IP address from [Managing the MongoDB Instance](Managing-the-MongoDB-Instance)).  A shortcut on OSX is to run `mongo $(boot2docker ip)`.

Finally, you can run some simple queries to verify that the data exists and run some queries.  

Some checks you can run are the following:

* Check the collections
```
show collections;
```

* show a single Encounter record
```
db.encounters.findOne();
```

* Query to find "How many patients had a systolic blood pressure (Name) with a value greater than 140mmHg (Value)?"
```
db.runCommand(
	{
		distinct: "encounters",
		key: "patient_id", 
		query: { 
			"observations.name": {$in: [5695930315, 5695930304, 5695930310]}, 
			"observations.name_type": 1, 
			"observations.value": {$gt: 140}
		}
	}
).values.length;
```
