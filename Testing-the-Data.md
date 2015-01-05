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
var getUnique = function(arrayIn) {
	var o = {}, returnVal = [], i, currObj;
	for (i = 0; currObj = arrayIn[i]; i=i+1) {
		o[currObj] = 1;
	};
	for (currObj in o) {
		returnVal.push(currObj);
	};
	return returnVal;
};

//assuming there is at least one object
var findMinMaxObservation = function(observations) {
	var i, max, min;
	for (i = 0; i < observations.length; i=i+1) {
		if (max == null || observations[i].value > max) {
			max = observations[i].value;
		}
		if (min == null || observations[i].value < min) {
			min = observations[i].value;
		}

	}
	return {
		min: min,
		max: max
	}
```