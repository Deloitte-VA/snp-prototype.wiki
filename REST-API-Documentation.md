##Controller for Assertion Objects
* _**Steps**_:

1. In the HTML header, specify `Content-Type = application/json`

2. Connect to the system, by using the URL below, the following are variables [server], [port], and [id] = id of the assertion (pces):
```
http://`server`:`port`/snp-prototype/**assertion**/`id`
```
_Example_:    http://`192.168.59.102`:`8080`/snp-prototype/assertion/`3049767496`   

* _**HTTP Method:GET**_

Example result after executing the GET method: 
```
{
    "id": 5695930304,
    "uuid": null,
    "desc": null
}
```
##Controller for Encounter Objects
* _**Steps**_:

1. Specify the HTML header: `Content-Type = application/json`

2. Similar to the Assertion Objects connection step, connect to system via URL shown below (with the same variables: [server], [port], and [id] = id of the encounter):
```
http://`server`:`port`/snp-prototype/**encounter**/`id`
```
* _**HTTP Method:GET**_

Example result after executing the GET method:    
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

##Controller for Patient Objects
*_**Steps**_:

1. Specify the HTML header: `Content-Type = application/json`

2. Connect to the system, with the following URL:
```
http://`server`:`port`/snp-prototype/**patient**/`id`
```
* _**HTTP Method:GET**_

Example result after executing the GET method: 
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

##Controller for XML Uploads of LEGO Data
* _**Steps**_:

1. Specify the HTML header: `Content-Type = application/xml`

2. Connect to the system, with the following URLs:
```
http://`server`:`port`/snp-prototype/**lego**
```
* _**HTTP Method:POST**_

Expected Return Status: 200 OK

* _**Steps**_:

1. Specify the HTML header: `Content-Type = multipart/form-data`

2. Connect to the system, with the following URLs:
```
http://`server`:`port`/snp-prototype/**lego/upload**
```
* _**HTTP Method:POST**_

Expected Return Status: 200 OK

