- [Plugins](#plugins)
  * [Pacs Query](#pacs-query)
  * [Pacs Retrieve](#pacs-retrieve)

## Plugins

### Pacs Query

#### Pre-condition

Pacs Query is id #1 in CUBE.

#### Call specifications

* requested url: `<protocol>://<domain>:<port>/api/v1/plugins/1/instances/`

* request method: `POST`

* payload:

```json

"template" : {
  "data": [
    {
      "name": "aet",
      "value": "CHIPS"
    },
    {
      "name": "aec",
      "value": "ORTHANC"
    },
    {
      "name": "server_ip",
      "value": "173.48.120.248"
    },
    {
      "name": "server_port",
      "value": "4242"
    },
  ]
}

```

#### Output

* success.txt

```json
{
    "command":"/usr/bin/findscu -xi -S  -k InstanceNumber -k ModalitiesInStudy -k NumberOfSeriesRelatedInstances -k PatientBirthDate -k PatientID -k PatientName -k PatientSex -k PerformedStationAETitle -k \"QueryRetrieveLevel=SERIES\" -k SeriesDate -k SeriesDescription -k SeriesInstanceUID -k StudyDate -k StudyDescription -k StudyInstanceUID  -aec ORTHANC -aet CHIPS 173.48.120.248 4242",
    "data":[
        {
            "InstanceNumber":{
                "label":"InstanceNumber",
                "tag":"0020,0013",
                "value":"1"
            },
            "ModalitiesInStudy":{
                "label":"ModalitiesInStudy",
                "tag":"0008,0061",
                "value":"no value provided"
            },
            "NumberOfSeriesRelatedInstances":{
                "label":"NumberOfSeriesRelatedInstances",
                "tag":"0020,1209",
                "value":"159"
            },
            "PatientBirthDate":{
                "label":"PatientBirthDate",
                "tag":"0010,0030",
                "value":"19550429"
            },
            "PatientID":{
                "label":"PatientID",
                "tag":"0010,0020",
                "value":"2491"
            },
            "PatientName":{
                "label":"PatientName",
                "tag":"0010,0010",
                "value":"ANONYMIZED"
            },
            "PatientSex":{
                "label":"PatientSex",
                "tag":"0010,0040",
                "value":"F"
            },
            "PerformedStationAETitle":{
                "label":"PerformedStationAETitle",
                "tag":"0040,0241",
                "value":"no value provided"
            },
            "QueryRetrieveLevel":{
                "label":"QueryRetrieveLevel",
                "tag":"0008,0052",
                "value":"SERIES"
            },
            "SeriesDate":{
                "label":"SeriesDate",
                "tag":"0008,0021",
                "value":"20110520"
            },
            "SeriesDescription":{
                "label":"SeriesDescription",
                "tag":"0008,103e",
                "value":"Sag FLAIR CUBE"
            },
            "SeriesInstanceUID":{
                "label":"SeriesInstanceUID",
                "tag":"0020,000e",
                "value":"1.2.840.113619.2.244.3596.11204986.22816.1305881092.579"
            },
            "SpecificCharacterSet":{
                "label":"SpecificCharacterSet",
                "tag":"0008,0005",
                "value":"ISO_IR 100"
            },
            "StudyDate":{
                "label":"StudyDate",
                "tag":"0008,0020",
                "value":"20110520"
            },
            "StudyDescription":{
                "label":"StudyDescription",
                "tag":"0008,1030",
                "value":"HIERRO EM"
            },
            "StudyInstanceUID":{
                "label":"StudyInstanceUID",
                "tag":"0020,000d",
                "value":"1.2.840.113619.2.244.3596.11204986.22816.1305881092.572"
            },
            "uid":{
                "label":"uid",
                "tag":0,
                "value":0
            }
        },
        {
            "InstanceNumber":{
                "label":"InstanceNumber",
                "tag":"0020,0013",
                "value":"2"
            },
            "ModalitiesInStudy":{
                "label":"ModalitiesInStudy",
                "tag":"0008,0061",
                "value":"no value provided"
            },
            "NumberOfSeriesRelatedInstances":{
                "label":"NumberOfSeriesRelatedInstances",
                "tag":"0020,1209",
                "value":"64"
            },
            "PatientBirthDate":{
                "label":"PatientBirthDate",
                "tag":"0010,0030",
                "value":"no value provided"
            },
            "PatientID":{
                "label":"PatientID",
                "tag":"0010,0020",
                "value":"ANON40034"
            },
            "PatientName":{
                "label":"PatientName",
                "tag":"0010,0010",
                "value":"patient 4"
            },
            "PatientSex":{
                "label":"PatientSex",
                "tag":"0010,0040",
                "value":"F"
            },
            "PerformedStationAETitle":{
                "label":"PerformedStationAETitle",
                "tag":"0040,0241",
                "value":"no value provided"
            },
            "QueryRetrieveLevel":{
                "label":"QueryRetrieveLevel",
                "tag":"0008,0052",
                "value":"SERIES"
            },
            "SeriesDate":{
                "label":"SeriesDate",
                "tag":"0008,0021",
                "value":"no value provided"
            },
            "SeriesDescription":{
                "label":"SeriesDescription",
                "tag":"0008,103e",
                "value":"SEIN 3MM"
            },
            "SeriesInstanceUID":{
                "label":"SeriesInstanceUID",
                "tag":"0020,000e",
                "value":"2.16.840.1.114362.1.6.5.5.15814.9350073386.448488583.438.11"
            },
            "SpecificCharacterSet":{
                "label":"SpecificCharacterSet",
                "tag":"0008,0005",
                "value":"ISO_IR 100"
            },
            "StudyDate":{
                "label":"StudyDate",
                "tag":"0008,0020",
                "value":"20170324"
            },
            "StudyDescription":{
                "label":"StudyDescription",
                "tag":"0008,1030",
                "value":"SEIN"
            },
            "StudyInstanceUID":{
                "label":"StudyInstanceUID",
                "tag":"0020,000d",
                "value":"2.16.840.1.114362.1.6.5.5.15814.9350073386.448488583.437.9"
            },
            "uid":{
                "label":"uid",
                "tag":0,
                "value":1
            }
        }
    ],
    "status":"success"
}
```

### Pacs Retrieve

#### Pre-condition

Pacs Retrieve is id #2 in CUBE.

The "previous plugin" must contain a "success.txt" file formatted as above.

The "previous plugin instance" is id #13

"series_uids" specified in the "retrieve" query are used to retrieve a specific series from "success.txt".

#### Call specifications

* requested url: `<protocol>://<domain>:<port>/api/v1/plugins/2/instances/`

* request method: `POST`

* payload:

```json

"template" : {
  "data": [
    {
      "name": "aet",
      "value": "CHIPS"
    },
    {
      "name": "aec",
      "value": "ORTHANC"
    },
    {
      "name": "server_ip",
      "value": "173.48.120.248"
    },
    {
      "name": "server_port",
      "value": "4242"
    },
    {
      "name": "previous_id",
      "value": "13"
    },
    {
      "name": "series_uids",
      "value": "1,0"
    }
  ]
}

```