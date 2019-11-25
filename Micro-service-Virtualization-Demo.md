### 1. Preparation
#### 1.1. Setup Docker environment in your computer
- install Docker Desktop on your computer

- Sign up Docker Hub at http://hub.docker.com/signup

- Log into Docker hub from terminal CLI of your computer

```shell
docker login
```

#### 1.2. Setup Couchbase Cluster in your computer
- start a Couchbase Docker container
```shell
docker run -d --name db -p 8091-8094:8091-8094 -p 11210:11210 couchbase
```

- access Couchbase admin console from browser
```html
https://localhost:8091
```

- following instructions to Setup New Cluster
  - make Cluster name as: **test**

- load sample Bucket: **beer-sample**

- add New User: **user**/**password**, and grant the user full accesses to bucket： **beer-sample**

#### 1.3. Start a Weave Docker container
```shell
docker container run -it -p 8080:8080 aftersound/weave:bundled-0.0.1-SNAPSHOT --name weave-bundled
```

#### 1.4. Pick a RESTful Client
Such as Postman

### 2. Service: **/beer-sample/beer**

- try following service request  

```html
http://localhost:8080/beer-sample/beer?id=21st_amendment_brewery_cafe-21a_ipa
```

```json
{
    "messages": [
        {
            "id": 101,
            "severity": "ERROR",
            "category": "REQUEST",
            "message": "Resource at path /beer-sample/beer is not available"
        }
    ]
}
```

- create service **/beer-sample/beer**

```html
POST: http://localhost:8080/admin/service/metadata/create
```

```json
{
  "path": "/beer-sample/beer",
  "paramFields": [
    {
      "name": "p1",
      "valueType": "String",
      "type": "Path",
      "multiValued": false,
      "constraint": {
        "type": "Required"
      }
    },
    {
      "name": "p2",
      "valueType": "String",
      "type": "Path",
      "multiValued": false,
      "constraint": {
        "type": "Required"
      }
    },
    {
      "name": "id",
      "valueType": "String",
      "type": "Query",
      "multiValued": false,
      "constraint": {
        "type": "Required"
      }
    }
  ],
  "executionControl": {
    "type": "Couchbase",
    "repository": {
      "id": "cluster.test.beer-sample",
      "getControl": {
        "timeout": 50
      }
    },
    "byKey": {
      "keyTemplate": "@{id}",
      "schemaSelector": "beer",
      "schemas": {
        "beer": {
          "format": "JSON",
          "schema": "io.aftersound.weave.schema.samples.Beer"
        }
      }
    }
  }
}
```

