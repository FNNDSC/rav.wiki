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

### Pacs Retrieve

#### Pre-condition

Pacs Retrieve is id #2 in CUBE.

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