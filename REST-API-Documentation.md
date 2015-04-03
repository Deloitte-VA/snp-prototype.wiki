## Resources for Assertion Objects
* _**HTTP Header**_: `Content-Type = application/json`
* _**HTTP Method**_: GET
* _**URL**_:`/assertion/[assertion_id]`

_Example URL: `http://192.168.59.102:8080/snp-prototype/assertion/5695930304`_

Example result: 
```
{
    "id": 5695930304,
    "uuid": null,
    "desc": null
}
```

## Resources for Encounter Objects
* _**HTTP Header**_: `Content-Type = application/json`
* _**HTTP Method**_: GET
* _**URL**_: `/encounter/[encounter_id]`

_Example URL: `http://192.168.59.102:8080/snp-prototype/encounter/3049593922`_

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
* _**HTTP Header**_: `Content-Type = application/json`
* _**HTTP Method**_: GET
* URL: `/patient/[patient_id]`

_Example URL: `http://192.168.59.102:8080/snp-prototype/patient/10000020`_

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

## Resources for XML Uploads of LEGO Data
* _**HTTP Header**_: `Content-Type = application/xml`
* _**HTTP Method**_: POST
* _**URLs**_: `/lego`

_Example URL: `http://192.168.59.102:8080/snp-prototype/lego/lego`_

Expected Return: No content - Status 200 OK

* _**HTTP Header**_: `Content-Type = multipart/form-data`
* _**HTTP Method**_: POST
* _**URLs**_: `/lego/upload`

_Example URL: `http://192.168.59.102:8080/snp-prototype/patient/lego/upload`_

Expected Return: No content - Status 200 OK

