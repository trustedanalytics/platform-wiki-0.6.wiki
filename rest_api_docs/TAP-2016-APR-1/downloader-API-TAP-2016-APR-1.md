

## Overview
Api endpoints for downloading files into TAP

### Contact information

### License information
License: Apache License Version 2.0
License URL: http://www.apache.org/licenses/LICENSE-2.0

### URI scheme
Host: hdfs-downloader.daily-nokrb.gotapaas.eu
BasePath: /

### Tags

* rest-file-store-service: Rest File Store Service
* rest-service: Rest Service


## Paths
### Adds download request
```
POST /rest/downloader/requests
```

#### Description

Privilege level: Consumer of this endpoint must have valid access token

#### Parameters
|Type|Name|Description|Required|Schema|Default|
|----|----|----|----|----|----|
|BodyParameter|request|request|true|Request||


#### Responses
|HTTP Code|Description|Schema|
|----|----|----|
|200|OK|DownloadRequest|


#### Consumes

* application/json

#### Produces

* */*

#### Tags

* rest-service

### Get download request data for given ID. Used mostly to check status
```
GET /rest/downloader/requests/{id}
```

#### Description

Privilege level: Consumer of this endpoint must have valid access token

#### Parameters
|Type|Name|Description|Required|Schema|Default|
|----|----|----|----|----|----|
|PathParameter|id|id|true|string||


#### Responses
|HTTP Code|Description|Schema|
|----|----|----|
|200|OK|DownloadRequest|


#### Consumes

* application/json

#### Produces

* */*

#### Tags

* rest-service

### Removes previously downloaded file
```
DELETE /rest/filestore/orgId/{orgId}/fileId/{id}/
```

#### Description

Privilege level: Consumer of this endpoint must be a member of specified organization based on valid access token

#### Parameters
|Type|Name|Description|Required|Schema|Default|
|----|----|----|----|----|----|
|PathParameter|orgId|orgId|true|string||
|PathParameter|id|id|true|string||


#### Responses
|HTTP Code|Description|Schema|
|----|----|----|
|200|OK|No Content|


#### Consumes

* application/json

#### Produces

* */*

#### Tags

* rest-file-store-service

## Definitions
### DownloadRequest
|Name|Description|Required|Schema|Default|
|----|----|----|----|----|
|callback||false|URL||
|downloadedBytes||false|integer (int64)||
|id||false|string||
|objectStoreId||false|string||
|orgUUID||false|string||
|savedObjectId||false|string||
|source||false|URI||
|state||false|enum (NEW, QUEUED, IN_PROGRESS, FAILED, DONE)||
|token||false|string||


### Request
|Name|Description|Required|Schema|Default|
|----|----|----|----|----|
|callback||false|string||
|orgUUID||false|string||
|source||false|string||


### URI
|Name|Description|Required|Schema|Default|
|----|----|----|----|----|
|absolute||false|boolean||
|authority||false|string||
|fragment||false|string||
|host||false|string||
|opaque||false|boolean||
|path||false|string||
|port||false|integer (int32)||
|query||false|string||
|rawAuthority||false|string||
|rawFragment||false|string||
|rawPath||false|string||
|rawQuery||false|string||
|rawSchemeSpecificPart||false|string||
|rawUserInfo||false|string||
|scheme||false|string||
|schemeSpecificPart||false|string||
|userInfo||false|string||


### URL
|Name|Description|Required|Schema|Default|
|----|----|----|----|----|
|authority||false|string||
|content||false|object||
|defaultPort||false|integer (int32)||
|file||false|string||
|host||false|string||
|path||false|string||
|port||false|integer (int32)||
|protocol||false|string||
|query||false|string||
|ref||false|string||
|userInfo||false|string||

