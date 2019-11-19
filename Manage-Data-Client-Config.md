This wiki documents how to manage data client config using built-in administration management services, simply focuses on how to do it on single Weave instance at http://localhost:8080.

Managing data client config is effectively managing data client instance which connects to target database/data storage system from Weave instance.

Virtualized micro-service could reference data client using identifier specified in service metadata.

## Create a data client config

Following sample service request will create a data client config if no existing one have the same id.

```html
POST: http://localhost:8080/admin/service/data-client-config/create
```

```json
{
  "type": "CouchbaseCluster",
  "id": "cluster.test",
  "options": {
    "nodes": "localhost",
    "username": "user",
    "password": "password"
  }
}
```

When DataClientFactory extension component associated with type: "CouchbaseCluster" is installed, a data client connects to target database will be created.

## List available data client configs

Following service request will list data client configs available on Weave instance.

```html
http://localhost:8080/admin/service/data-client-config/list
```

## Update a data client config

Following service request will update an existing data client config on Weave instance. This will affect existing data client. How existing data client will be affected is up to corresponding data client factory.

```html
PUT: http://localhost:8080/admin/service/data-client-config/update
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

## Delete a data client config

Following sample service request will delete an existing data client config on Weave instance. This will effectively destroy corresponding data client.

```html
DELETE: http://localhost:8080/admin/service/data-client-config/delete?type=CouchbaseCluster&id=cluster.test
```