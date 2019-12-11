A demo session on **Micro-service Virtualization in Weave** was held on 11/22/2019 and its compact version of screen recording video, which runs about 12 minutes, is available at [Youtube](https://youtu.be/5lk-AvQb-HI), which doesn't have sound.

This wiki describes the steps involved in the demo. 

### 1. Preparation
#### 1.1. Setup Docker environment in your computer
Free free to skip if your computer already has Docker installed.

- install Docker Desktop on your computer

- Sign up Docker Hub at http://hub.docker.com/signup

- Log into Docker hub from terminal CLI of your computer

```shell
docker login
```

#### 1.2. Setup Couchbase Cluster in your computer
- start a Couchbase Docker container
```shell
docker pull couchbase:latest
docker run -d --name db -p 8091-8094:8091-8094 -p 11210:11210 couchbase:latest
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

[Weave Docker image](https://hub.docker.com/r/aftersound/weave):bundled-0.0.1-SNAPSHOT has bundled all extension components needed for the demos.

```shell
docker pull aftersound/weave:bundled-0.0.1-SNAPSHOT
docker container run -it -p 8080:8080 aftersound/weave:bundled-0.0.1-SNAPSHOT --name weave-bundled
```

#### 1.4. Pick a RESTful Client
Such as Postman

#### 1.5. Get a bit familiar with involved extension components
- [{Endpoint,CouchbaseClusterFactory,Cluster} and {Endpoint,CouchbaseBucketFactory,Bucket}](https://github.com/aftersound/weave-managed-extensions/tree/master/weave-service-extensions/weave-service-couchbase)
- [{CouchbaseExecutionControl,CouchbaseServiceExecutor,Response}](https://github.com/aftersound/weave-managed-extensions/tree/master/weave-service-extensions/weave-service-couchbase)

### 2. Demos

#### 2.1 Demo 1: **/beer-sample/beer**

- try following service request and it's expected to return error response as below simply because no such service exists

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
      "schema": {
        "selector": "beer",
        "selections": {
          "beer": {
            "format": "JSON",
            "schema": "io.aftersound.weave.schema.samples.Beer"
          }
        }
      }
    }
  }
}
```

- try the same service request again and it's expected to return a different error response. Reason is the virtualized micro-service tries to access Couchbase bucket with id **cluster.test.beer-sample** but it's not there.

```html
http://localhost:8080/beer-sample/beer?id=21st_amendment_brewery_cafe-21a_ipa
```

```json
{
    "messages": [
        {
            "id": 500,
            "severity": "ERROR",
            "category": "SERVICE",
            "message": "Internal service error"
        }
    ]
}
```

- create needed data client configs to make Weave instance to create data client connects to target Couchbase cluster set up minutes ago. **Assume** your computer IP address is **192.168.1.150**

```html
POST: http://localhost:8080/admin/service/data-client-config/create
```

```json
{
  "type": "CouchbaseCluster",
  "id": "cluster.test",
  "options": {
    "nodes": "192.168.1.150",
    "username": "user",
    "password": "password"
  }
}
```

```json
{
  "type": "CouchbaseBucket",
  "id": "cluster.test.beer-sample",
  "options": {
    "clusterId": "cluster.test",
    "bucket": "beer-sample"
  }
}
```

- try the same service request again and it's expected to return a meaningful response as below

```html
http://localhost:8080/beer-sample/beer?id=21st_amendment_brewery_cafe-21a_ipa
```

```json
{
    "abv": 7,
    "brewery_id": "21st_amendment_brewery_cafe",
    "category": "North American Ale",
    "description": "Deep golden color. Citrus and piney hop aromas. Assertive malt backbone supporting the overwhelming bitterness. Dry hopped in the fermenter with four types of hops giving an explosive hop aroma. Many refer to this IPA as Nectar of the Gods. Judge for yourself. Now Available in Cans!",
    "ibu": 0,
    "name": "21A IPA",
    "srm": 0,
    "style": "American-Style India Pale Ale",
    "type": "beer",
    "upc": 0,
    "updated": "2010-07-22 20:00:20"
}
```

- first service at **/beer-sample/beer** is virtualized/realized

#### 2.2. Demo 2: **/beer-sample/brewery**

- try following service request and it's expected to return error response as below

```html
http://localhost:8080/beer-sample/brewery?id=21st_amendment_brewery_cafe
```

```json
{
    "messages": [
        {
            "id": 101,
            "severity": "ERROR",
            "category": "REQUEST",
            "message": "Resource at path /beer-sample/brewery is not available"
        }
    ]
}
```

- create service **/beer-sample/brewery**

```html
POST: http://localhost:8080/admin/service/metadata/create
```

```json
{
  "path": "/beer-sample/brewery",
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
      "schema": {
        "selector": "brewery",
        "selections": {
          "brewery": {
            "format": "JSON",
            "schema": "io.aftersound.weave.schema.samples.Brewery"
          }
        }
      }
    }
  }
}
```

- try the same service request again and it's expected to return a meaningful response as below

```html
http://localhost:8080/beer-sample/brewery?id=21st_amendment_brewery_cafe
```

```json
{
    "address": [
        "563 Second Street"
    ],
    "city": "San Francisco",
    "code": "94107",
    "country": "United States",
    "description": "The 21st Amendment Brewery offers a variety of award winning house made brews and American grilled cuisine in a comfortable loft like setting. Join us before and after Giants baseball games in our outdoor beer garden. A great location for functions and parties in our semi-private Brewers Loft. See you soon at the 21A!",
    "geo": {
        "accuracy": "ROOFTOP",
        "lat": 37.7825,
        "lon": -122.393
    },
    "name": "21st Amendment Brewery Cafe",
    "phone": "1-415-369-0900",
    "state": "California",
    "type": "brewery",
    "updated": "2010-10-24 13:54:07",
    "website": "http://www.21st-amendment.com/"
}
```

- second service at **/beer-sample/brewery** is virtualized/realized

#### 2.3. Demo 3: **/beer-sample/brewery/{brewery}/beer/{beer}**

- try following service request and it's expected to return error response as below

```html
http://localhost:8080/beer-sample/brewery/21st_amendment_brewery_cafe/beer/21a_ipa
```

```json
{
    "messages": [
        {
            "id": 101,
            "severity": "ERROR",
            "category": "REQUEST",
            "message": "Resource at path /beer-sample/brewery/21st_amendment_brewery_cafe/beer/21a_ipa is not available"
        }
    ]
}
```

- create service **/beer-sample/brewery/{brewery}/beer/{beer}**

```html
POST: http://localhost:8080/admin/service/metadata/create
```

```json
{
    "path": "/beer-sample/brewery/{brewery}/beer/{beer}",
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
            "name": "brewery",
            "valueType": "String",
            "type": "Path",
            "multiValued": false,
            "constraint": {
                "type": "Required"
            }
        },
        {
            "name": "p4",
            "valueType": "String",
            "type": "Path",
            "multiValued": false,
            "constraint": {
                "type": "Required"
            }
        },
        {
            "name": "beer",
            "valueType": "String",
            "type": "Path",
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
            "keyTemplate": "@{brewery}-@{beer}",
            "schema": {
                "selector": "beer",
                "selections": {
                    "beer": {
                        "format": "JSON",
                        "schema": "io.aftersound.weave.schema.samples.Beer"
                    }
                }
            }
        }
    }
}
```

- try the same service request again and it's expected to return a response as below

```html
http://localhost:8080/beer-sample/brewery/21st_amendment_brewery_cafe/beer/21a_ipa
```

```json
{
    "abv": 7,
    "brewery_id": "21st_amendment_brewery_cafe",
    "category": "North American Ale",
    "description": "Deep golden color. Citrus and piney hop aromas. Assertive malt backbone supporting the overwhelming bitterness. Dry hopped in the fermenter with four types of hops giving an explosive hop aroma. Many refer to this IPA as Nectar of the Gods. Judge for yourself. Now Available in Cans!",
    "ibu": 0,
    "name": "21A IPA",
    "srm": 0,
    "style": "American-Style India Pale Ale",
    "type": "beer",
    "upc": 0,
    "updated": "2010-07-22 20:00:20"
}
```

- third service at **/beer-sample/brewery/{brewery}/beer/{beer}** is virtualized/realized

#### 2.4. Demo 4: **/beer-sample/{type}/{id}**

- try following service requests and it's expected to return error responses as below

```html
http://localhost:8080/beer-sample/brewery/21st_amendment_brewery_cafe
http://localhost:8080/beer-sample/beer/21st_amendment_brewery_cafe-21a_ipa
```

```json
{
    "messages": [
        {
            "id": 101,
            "severity": "ERROR",
            "category": "REQUEST",
            "message": "Resource at path /beer-sample/brewery/21st_amendment_brewery_cafe is not available"
        }
    ]
}
```

```json
{
    "messages": [
        {
            "id": 101,
            "severity": "ERROR",
            "category": "REQUEST",
            "message": "Resource at path /beer-sample/beer/21st_amendment_brewery_cafe-21a_ipa is not available"
        }
    ]
}
```

- create service **/beer-sample/{type}/{id}**

```html
POST: http://localhost:8080/admin/service/metadata/create
```

```json
{
  "path": "/beer-sample/{type}/{id}",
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
      "name": "type",
      "valueType": "String",
      "type": "Path",
      "multiValued": false,
      "constraint": {
        "type": "Required"
      },
      "validation": {
        "type": "AllowedValues",
        "valueSet": [
          "brewery",
          "beer"
        ]
      }
    },
    {
      "name": "id",
      "valueType": "String",
      "type": "Path",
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
      "schema": {
        "selector": "@if{type=='brewery'}brewery@else{}beer@end{}",
        "selections": {
          "brewery": {
            "format": "JSON",
            "schema": "io.aftersound.weave.schema.samples.Brewery"
          },
          "beer": {
            "format": "JSON",
            "schema": "io.aftersound.weave.schema.samples.Beer"
          }
        }
      }
    }
  }
}
```

- try the same service requests again and it's expected to return a meaningful responses as below

```html
http://localhost:8080/beer-sample/brewery/21st_amendment_brewery_cafe
http://localhost:8080/beer-sample/beer/21st_amendment_brewery_cafe-21a_ipa
```

```json
{
    "address": [
        "563 Second Street"
    ],
    "city": "San Francisco",
    "code": "94107",
    "country": "United States",
    "description": "The 21st Amendment Brewery offers a variety of award winning house made brews and American grilled cuisine in a comfortable loft like setting. Join us before and after Giants baseball games in our outdoor beer garden. A great location for functions and parties in our semi-private Brewers Loft. See you soon at the 21A!",
    "geo": {
        "accuracy": "ROOFTOP",
        "lat": 37.7825,
        "lon": -122.393
    },
    "name": "21st Amendment Brewery Cafe",
    "phone": "1-415-369-0900",
    "state": "California",
    "type": "brewery",
    "updated": "2010-10-24 13:54:07",
    "website": "http://www.21st-amendment.com/"
}
```

```json
{
    "abv": 7,
    "brewery_id": "21st_amendment_brewery_cafe",
    "category": "North American Ale",
    "description": "Deep golden color. Citrus and piney hop aromas. Assertive malt backbone supporting the overwhelming bitterness. Dry hopped in the fermenter with four types of hops giving an explosive hop aroma. Many refer to this IPA as Nectar of the Gods. Judge for yourself. Now Available in Cans!",
    "ibu": 0,
    "name": "21A IPA",
    "srm": 0,
    "style": "American-Style India Pale Ale",
    "type": "beer",
    "upc": 0,
    "updated": "2010-07-22 20:00:20"
}
```

- fourth service at **/beer-sample/{type}/{id}** is virtualized/realized

### 3.QA
Hope you enjoy the demos.
 