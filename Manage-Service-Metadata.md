This wiki documents how to manage service metadata using built-in administration management services, simply focuses on how to do it on single Weave instance at http://localhost:8080.

Managing service metadata is effectively managing micro-service virtualization. 

## Create a service metadata

Following sample service request will create a service metadata if no existing one have the same id.

```html
POST: http://localhost:8080/admin/service-metadata/create
```

```json
{
  "id": "/echo",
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
      "name": "q1",
      "valueType": "String",
      "type": "Query",
      "multiValued": false,
      "constraint": {
        "type": "Required"
      }
    },
    {
      "name": "q2",
      "valueType": "String",
      "type": "Query",
      "multiValued": true,
      "constraint": {
        "type": "Required"
      }
    },
    {
      "name": "q3",
      "valueType": "String",
      "type": "Query",
      "multiValued": false,
      "constraint": {
        "type": "SoftRequired",
        "requiredWhen": {
          "otherParamNames": [
            "q4"
          ],
          "condition": "AllOtherNotExist"
        }
      }
    },
    {
      "name": "q4",
      "valueType": "String",
      "type": "Query",
      "multiValued": false,
      "constraint": {
        "type": "SoftRequired",
        "requiredWhen": {
          "otherParamNames": [
            "q3"
          ],
          "condition": "AllOtherNotExist"
        }
      }
    },
    {
      "name": "d1",
      "valueType": "String",
      "type": "Derived",
      "multiValued": false,
      "constraint": {
        "type": "Required"
      },
      "deriveControl": {
        "type": "Alias",
        "from": "q1"
      }
    },
    {
      "name": "d2",
      "valueType": "String",
      "type": "Derived",
      "multiValued": true,
      "constraint": {
        "type": "Required"
      },
      "deriveControl": {
        "type": "Mapping",
        "from": "q2",
        "valueMapping": {
          "q2v1": "d1v1",
          "q2v2": "d1v2"
        }
      }
    }
  ],
  "executionControl": {
    "type": "Demo"
  }
}
```

When ServiceExecutor extension component associated with type: "Demo" is installed, a micro-service will be virtualized/created/realized and available at,  

```html
http://localhost:8080/echo
```

## List virtualized micro-services

Following service request will list service metadata available on Weave instance.

```html
http://localhost:8080/admin/service-metadata/list
```

## Update a service metadata

Following service request will update an existing service metadata on Weave instance. This will effectively update  corresponding virtualized micro-service.

```html
PUT: http://localhost:8080/admin/service-metadata/update
```

```json
{
  "id": "/echo",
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
      "name": "q1",
      "valueType": "String",
      "type": "Query",
      "multiValued": false,
      "constraint": {
        "type": "Required"
      }
    },
    {
      "name": "q2",
      "valueType": "String",
      "type": "Query",
      "multiValued": true,
      "constraint": {
        "type": "Required"
      }
    },
    {
      "name": "q3",
      "valueType": "String",
      "type": "Query",
      "multiValued": false,
      "constraint": {
        "type": "SoftRequired",
        "requiredWhen": {
          "otherParamNames": [
            "q4"
          ],
          "condition": "AllOtherNotExist"
        }
      }
    },
    {
      "name": "q4",
      "valueType": "String",
      "type": "Query",
      "multiValued": false,
      "constraint": {
        "type": "SoftRequired",
        "requiredWhen": {
          "otherParamNames": [
            "q3"
          ],
          "condition": "AllOtherNotExist"
        }
      }
    },
    {
      "name": "q5",
      "valueType": "String",
      "type": "Query",
      "multiValued": false,
      "constraint": {
        "type": "Optional"
      }
    },
    {
      "name": "d1",
      "valueType": "String",
      "type": "Derived",
      "multiValued": false,
      "constraint": {
        "type": "Required"
      },
      "deriveControl": {
        "type": "Alias",
        "from": "q1"
      }
    },
    {
      "name": "d2",
      "valueType": "String",
      "type": "Derived",
      "multiValued": true,
      "constraint": {
        "type": "Required"
      },
      "deriveControl": {
        "type": "Mapping",
        "from": "q2",
        "valueMapping": {
          "q2v1": "d1v1",
          "q2v2": "d1v2"
        }
      }
    }
  ],
  "executionControl": {
    "type": "Demo"
  }
}
```

## Delete a service metadata

Following service request will delete an existing service metadata on Weave instance. This will effectively destroy corresponding virtualized micro-service.

```html
DELETE: http://localhost:8080/admin/service-metadata/delete?id=/echo
```