### CouchbaseServiceExecutor
#### Overview
| Nominal Type Name | Source | Library |
|-------------------|--------------|------------|
|Couchbase|[Source](https://github.com/aftersound/weave-managed-extensions/blob/master/weave-service-extensions/weave-service-couchbase)|[Library]()|

#### Execution Control JSON Examples
**1.Read data by lookup key**

```json
{
  "id": "/beer-sample",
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
      "schemaSelector": "@if{id.indexOf('-')<0}s1@else{}s2@end{}",
      "schemas": {
        "s1": {
          "format": "JSON",
          "schema": "io.aftersound.weave.schema.samples.Brewery"
        },
        "s2": {
          "format": "JSON",
          "schema": "io.aftersound.weave.schema.samples.Beer"
        }
      }
    }
  }
}
```

- byKey.keyTemplate  
[MVEL](http://mvel.documentnode.com/) template for Couchbase document key
- byKey.schemaSelector  
[MVEL](http://mvel.documentnode.com/) template for schema selector, which is used to determine id of schema, which in turn will be used to deserialize data read from Couchbase with document key
- byKey.schemas  
data schemas, each with an identifier 