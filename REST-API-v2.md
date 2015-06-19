# MOLGENIS REST API v2
For query syntax see [RSQL parser](https://github.com/jirutka/rsql-parser).

### Entity: Read
Key | Type | Description
--- | --- | ---
*attrs* | Comma-separated string | Defines which fields in the API response to select
*_method* | HTTP method | Tunnel request through defined method over default API operation

*Request*
```
GET http://your.molgenis.url/api/v2/<entity_name>/<entity_id>
GET http://your.molgenis.url/api/v2/<entity_name>/<entity_id>?attrs=attr0
GET http://your.molgenis.url/api/v2/<entity_name>/<entity_id>?attrs=attr0,attr1
GET http://your.molgenis.url/api/v2/<entity_name>/<entity_id>?attrs=attr0(subattr0,subattr1),attr1(*)
```
```
POST http://your.molgenis.url/api/v2/<entity_name>/<entity_id>?_method=GET
```
```
POST http://your.molgenis.url/api/v2/<entity_name>/<entity_id>?_method=GET
attrs=attr0(subattr0,subattr1),attr1(*)
```

### Entity: Delete

*Request*
```
DELETE http://your.molgenis.url/api/v2/<entity_name>/<entity_id>
```

### Entity collection: Read

Key | Type | Description
--- | --- | ---
*q* | Query string in RSQL | RSQL query to filter the entity collection response
*sort* | Query string in RSQL | Defines how entity collection response is sorted
*attrs* | Comma-separated string | Defines which fields in the API response to select
*start* | int | Offset in resource collection
*num* | int | Number of resources to retrieve starting at *start*
*_method* | HTTP method | Tunnel request through defined method over default API operation

```
GET http://your.molgenis.url/api/v2/<entity_name>
GET http://your.molgenis.url/api/v2/<entity_name>?attrs=attr0
GET http://your.molgenis.url/api/v2/<entity_name>?attrs=attr0,attr1
GET http://your.molgenis.url/api/v2/<entity_name>?attrs=attr0(subattr0,subattr1),attr1(*)
GET http://your.molgenis.url/api/v2/<entity_name>?sort=attr0
GET http://your.molgenis.url/api/v2/<entity_name>?sort=attr0:asc
GET http://your.molgenis.url/api/v2/<entity_name>?sort=attr0:desc
GET http://your.molgenis.url/api/v2/<entity_name>?sort=attr0:desc,attr1
GET http://your.molgenis.url/api/v2/<entity_name>?start=40&num=20
GET http://your.molgenis.url/api/v2/<entity_name>?q=attr0==val
GET http://your.molgenis.url/api/v2/<entity_name>?q=attr0!=val
GET http://your.molgenis.url/api/v2/<entity_name>?q=attr0!=val;q=attr1=ge=5
```