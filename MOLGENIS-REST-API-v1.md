# MOLGENIS REST API v1

## REST API v1.1 Resources
Your MOLGENIS data model defines the resources and resource collections that can be accessed and modified. Lets assume that your data model contains the entities DataSet, Protocol and Feature. The REST API will consist of the following endpoints:

### Resource collections
```
http://<your molgenis URL>/api/v1/dataset
http://<your molgenis URL>/api/v1/protocol
http://<your molgenis URL>/api/v1/feature
```
```
GET http://<your molgenis URL>/api/v1/dataset 
```
```javascript
{
    "href": "/api/v1/dataset",
    "start": 0,
    "num": 100,
    "total": 2,
    "items": [{
        "href": "/api/v1/dataset/1",
        "name": "My first data set",
        "protocol": {
            "href": "/api/v1/dataset/1/protocol"
        },{
        "href": "/api/v1/dataset/2",
        "name": "My second data set",
        "protocol": {
            "href": "/api/v1/dataset/2/protocol"
        }
    }]
}
```
### Resources
http://<your molgenis URL>/api/v1/dataset/<entity id>
http://<your molgenis URL>/api/v1/protocol/<entity id>
http://<your molgenis URL>/api/v1/feature/<entity id>

## Authentication

## Endpoints


