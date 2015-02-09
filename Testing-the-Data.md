First, make sure that your mongoDB instance is [up and running](Managing-the-MongoDB-Instance).

Next, use the client to [connect with the MongoDB instance](Connecting-to-the-MongoDB-Instance).

Finally, you can run some simple queries to verify that the data exists and run some queries.  

Some checks you can run are the following (Please note that some of the values are hard coded values that we expect from an external system.  This is based on the [data file](https://github.com/jlgrock/snp-prototype/blob/master/docker/data/test-data.js) that is bootstrapped):

* Check the collections
```
show collections;
```

* show a single Encounter record
```
db.encounters.findOne();
```
----------------------
To run the queries below, download the files in the "test queries" folder on GitHub and run the commands listed below (replace "localpath" with the path to the individual files on your local drive). Alternatively, you can copy and paste the queries into the Mongo shell individually to get the same results.

* **Query to find "How many patients had a Systolic blood pressure with a value greater than 140mmHg (Value)?"**
```
var x = load("/bootstrap/test_queries/query1.js")
```
or

```
db.runCommand(
	{
		distinct: "encounters",
		key: "patient_id", 
		query: { 
			"observations.name": {$in: [5695930304, 5695930310]}, 
			"observations.name_type": 1, 
			"observations.value": {$gt: 140}
		}
	}
).values.length;
```

This query can also be run in the **aggregation pipeline**:

```
var x = load("/bootstrap/test_queries/query1_aggregation.js")
```
or
```
db.encounters.aggregate([
	{
		$match: {
			"observations.name": {$in: [5695930304, 5695930310]},
			"observations.name_type": 1,
			"observations.value": {$gt: 140}	
		}
	},
	{
		$group: {
			_id: "$patient_id",
			patientsum: { $sum: 1 }
		}
	},
	{
		$group: {
			_id: 1,
			sum: { $sum: 1 }
		}
	}
]).next().sum;
```

This query can also be run in the **map-reduce framework**:

```
var x = load("/bootstrap/test_queries/query1_mapreduce.js")
```
or
```
var map1 = function() {
	var i;
	
	for (i=0; i < this.observations.length; i=i+1) {
		if ( this.observations[i].name == 5695930304, 5695930310 
				&& this.observations[i].name_type == 1 
				&& this.observations[i].value > 140 ) {
			emit( this.patient_id, 1 );
			return;
		}
	}
};

//to scale without issue, this requires a 2nd-pass over the collection
var map2 = function() {
	emit(1, { count: 1 });
};

//same reduce phase can be run for both
var reduce = function(key, values) {
	var count = 0;

 	values.forEach( function(v) { count += v['count']; } );

	return { count: count };
};

db.encounters.mapReduce(map1, reduce, { out: "encounters_results" });

db.encounters_results.mapReduce(map2, reduce, { out: "encounters_results_distinct" });

db.encounters_results_distinct.findOne().value.count;

//cleanup the temporary tables
db.encounters_results.drop();
db.encounters_results_distinct.drop();
```

* **Query to find "How many patients had a greater than 10mm HG (systolic blood pressure) difference between the right arm and the left arm?**

```
var x = load("/bootstrap/test_queries/query2.js")
```
or
```
function contains(a, obj) {
    for (var i = 0; i < a.length; i++) {
        if (a[i] === obj) {
            return true;
        }
    }
    return false;
}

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

//assuming there is at least one object and this applies only to the right arm
var findMinMaxObservation = function(observations) {
	var i, max, min;
	for (i = 0; i < observations.length; i=i+1) {
		if (contains([5695930304], observations[i].name)) {
			if (max == null || observations[i].value > max) {
				max = observations[i].value;
			}
			if (min == null || observations[i].value < min) {
				min = observations[i].value;
			}
		}
	}
	return {
		min: min,
		max: max
	};
};

var patient_ids = [];
var myRightArmEncounters = db.encounters.find(
	{
		"observations.name": {$in: [5695930304]}, 
		"observations.name_type": 1
	}, {
		_id: true,
		"observations.value": true,
		"observations.name": true,
		patient_id: true,
		date: true
	}
).toArray();

for (var i = 0; i < myRightArmEncounters.length; i++) {
    //query for all left arm encounters that have the same patient for a right arm encounter and a value difference of +-10
    var minMaxObservation, minObservationValue, maxObservationValue;

    minMaxObservation = findMinMaxObservation(myRightArmEncounters[i].observations);
    minObservationValue = minMaxObservation.min;
    maxObservationValue = minMaxObservation.max;
    var myLeftArmEncounters = db.encounters.find(
        { $and: [
            {
                "observations.name": {$in: [5695930310]}, 
                "observations.name_type": 1, 
                patient_id: myRightArmEncounters[i].patient_id,
                date: myRightArmEncounters[i].date
            }, 
            { $or: [
                    {"observations.value": { $gt: maxObservationValue+10}}, 
                    {"observations.value": { $lt: minObservationValue-10}}
            ]}
        ]}, 
    {patient_id: true}).toArray();

    myLeftArmEncounters.forEach(function(obj) { patient_ids.push(obj.patient_id); });
}
getUnique(patient_ids).length;

```