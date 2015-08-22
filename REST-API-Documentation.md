## Resources for Classified Assertion Objects
This REST endpoint pulls back the classified post coordinated expression/assertion
* _**HTTP Header**_: `Content-Type = application/json`
* _**HTTP Method**_: GET
* _**URL**_:`/services/assertion/[assertion_id]`

_Example URL: `http://192.168.59.102:8080/snpweb/services/assertion/5695930304`_

Example result: 
```
{
    "id": 5695930304,
    "uuid": null,
    "desc": "5695930315 |Systolic Blood Pressure (Observable Entity)| + 5695444314 |Procedure on upper arm| + 5695444316 |Right upper arm structure (body structure)|"
}
```

## Resources for Encounter Objects
This REST endpoint pulls back the encounter domain object, by the id
* _**HTTP Header**_: `Content-Type = application/json`
* _**HTTP Method**_: GET
* _**URL**_: `/services/encounter/[encounter_id]`

_Example URL: `http://192.168.59.102:8080/snpweb/services/encounter/55a7fab8daafacc0dc684f75`_

Example result:
```
{  
     "id": 3049593922,  
     "patientId": 3049593922,  
     "date": {  
         "year": 8351474,  
         "month": "JULY",  
         "chronology": {  
             "calendarType": "iso8601",  
             "id": "ISO"  
         },  
         "dayOfMonth": 27,  
         "dayOfWeek": "MONDAY",  
         "era": "CE",  
         "dayOfYear": 208,  
         "leapYear": false,  
         "monthValue": 7  
     },  
     "type": -1245373374,  
     "reasonForVisit": "Emergency room visit for heart palpitations.",  
     "observations": [  
         {  
             "name": {  
                 `"value": 5695930304,  
                 `"type": "LONG"  
             },  
             "value": {  
                 "value": 110,  
                 "type": "INTEGER"  
             },  
             "applies": null,  
             "issued": null,  
             "identifier": null,  
             "subject": null  
         },  
         {  
             "name": {  
                 "value": 5695930310,  
                 "type": "LONG"  
             },  
             "value": {  
                 "value": 145,  
                 "type": "INTEGER"  
             },  
             "applies": null,  
             "issued": null,  
             "identifier": null,  
             "subject": null  
         }  
     ]  
} 
```

## Resources for Patient Objects
This REST endpoint pulls back the patient domain object, by the id
* _**HTTP Header**_: `Content-Type = application/json`
* _**HTTP Method**_: GET
* URL: `/services/patient/[patient_id]`

_Example URL: `http://192.168.59.102:8080/snpweb/services/patient/55a7d59bdaafacc0dc684f44`_

Example result: 
```
{
    "id": 10000020,
    "firstName": "Liberty",
    "middleName": "Vinzent",
    "lastName": "Coel",
    "dateOfBirth": {
        "year": 1955,
        "month": "APRIL",
        "dayOfMonth": 15,
        "dayOfWeek": "FRIDAY",
        "era": "CE",
        "dayOfYear": 105,
        "leapYear": false,
        "monthValue": 4,
        "chronology": {
            "calendarType": "iso8601",
            "id": "ISO"
        }
    },
    "gender": "MALE",
    "race": "ASIAN"
}
```

## Resources for Patient Searches
This will do a search for any patient that has an observation that matches any kind of observation matching the post coordinated expression passed in.  Specifically, it matches the post coordinated expression by native identifier (nid). 
* _**HTTP Header**_: `Content-Type = application/json`
* _**HTTP Method**_: GET
* URL: `/services/patient/search?observation=4&provenance=6&value=12` or `/services/patient/search?observation=4`

_Example URL: `http://192.168.59.102:8080/snpweb/services/patient/search?observation=4,provenance=6,value=12` or `http://192.168.59.102:8080/snpweb/services/patient/search?observation=4`_

## Resources for Uploading Data

### Classifying Lego Data
* _**HTTP Header**_: `Content-Type = multipart/form-data`
* _**File Content-Type**_: application/lego+xml
* _**HTTP Method**_: POST
* _**URLs**_: `/services/classifier`
_Example URL: `http://192.168.59.102:8080/snpweb/services/classifier/`_

Lego data currently represents the question/answer pairs in the form of [Post Coordinated Expressions](http://ontogenesis.knowledgeblog.org/1305) that can be used to classify patient data.  To upload question/answer pairs, in the format of Lego XML.  Currently, SNP can process Destination, Discernable, Expression, Lego, and LegoList tags, classify these and store these to the appropriate collections in MongoDB.

Expected Return: No content - Status 200 OK

### Storing/Classifying Fhir Data
* _**HTTP Header**_: `Content-Type = multipart/form-data`
* _**File Content-Type**_: application/fhir+xml
* _**HTTP Method**_: POST
* _**URLs**_: `/services/classifier`
_Example URL: `http://192.168.59.102:8080/snpweb/services/classifier/`_
Expected Return: No content - Status 200 OK

Fhir Documents currently represent the patient data representing one or more visits to a health care provider.  The Fhir processor can currently handle Condition, Encounter, Observation, Patient, and Procedure tags.  Although it is possible to store Post Coordinated Expressions in the form of Strings, SNP cannot currently process these.  Also, it is currently not possible to ingest Fhir Bundles.  Each Fhir element must currently be processed individually.

### Querying the Classifier for a Logic Graph
* _**HTTP Header**_: `Content-Type = application/json`
* _**HTTP Method**_: GET
* URL: `/services/classifier/[nid]`

_Example URL: `http://192.168.59.102:8080/snpweb/services/classifier/5`_

Example result: 

This will return the appropriate classifier for a logic graph.  This will get this from the classification system, rather than the pce collection, like the classified assertion description.  However, the results should be similar.
