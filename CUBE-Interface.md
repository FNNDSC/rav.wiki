- [Plugins](#plugins)
  * [Pacs Query](#pacs-query)
  * [Pacs Retrieve](#pacs-retrieve)

## Plugins

### Pacs Query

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