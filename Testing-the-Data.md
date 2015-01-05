First, make sure that your mongoDB instance is [up and running](Managing-the-MongoDB-Instance).

Next, use the client to [connect with the MongoDB instance](Connecting-to-the-MongoDB-Instance).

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

* Query to find "How many patients had a greater than 10mm HG (systolic blood pressure) difference between the right arm and the left arm?
```
