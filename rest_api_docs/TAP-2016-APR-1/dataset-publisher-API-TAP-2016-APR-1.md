

## Overview
Api endpoints for exposing datasets as Hive tables

### Contact information

### License information
License: Apache License Version 2.0
License URL: http://www.apache.org/licenses/LICENSE-2.0

### URI scheme
Host: hive.daily-kerberos.gotapaas.eu
BasePath: /

### Tags

* hive-controller: Hive Controller


## Paths
### Drop Hive table
```
DELETE /rest/tables
```

#### Description

Privilege level: Consumer of this endpoint must be a member of specified organization

#### Parameters
|Type|Name|Description|Required|Schema|Default|
|----|----|----|----|----|----|
|BodyParameter|metadata|metadata|true|Metadata||
|QueryParameter|scope|scope|false|ref||


#### Responses
|HTTP Code|Description|Schema|
|----|----|----|
|200|OK|No Content|


#### Consumes

* application/json

#### Produces

* */*

#### Tags

* hive-controller

### Create Hive table
```
POST /rest/tables
```

#### Description

Privilege level: Consumer of this endpoint must be a member of specified organization

#### Parameters
|Type|Name|Description|Required|Schema|Default|
|----|----|----|----|----|----|
|BodyParameter|metadata|metadata|true|Metadata||


#### Responses
|HTTP Code|Description|Schema|
|----|----|----|
|201|Created|CreateTableResponse|


#### Consumes

* application/json

#### Produces

* */*

#### Tags

* hive-controller

## Definitions
### CreateTableResponse
|Name|Description|Required|Schema|Default|
|----|----|----|----|----|
|arcadia_url||false|string||
|hue_url||false|string||


### Metadata
|Name|Description|Required|Schema|Default|
|----|----|----|----|----|
|dataSample||false|string||
|isPublic||false|boolean||
|orgUUID||false|string||
|targetUri||false|string||
|title||false|string||


