This wiki documents how to manage job spec(s) using built-in administration management services, simply focuses on how to do it on single Weave instance at http://localhost:8080.

## Create a service metadata

Following sample service request will create a job spec if no existing one has the same id.

```html
POST: http://localhost:8080/admin/job-spec/create
```

```json
{
  "type": "FT",
  "id": "ft-pilot",
  "dataSourceControls": [
    {
      "type": "SWIFT",
      "id": "swift456",
      "options": {
        "tenantId": "test",
        "tenantName": "test",
        "authUrl": "http://localhost:5000/v2.0/tokens",
        "username": "test",
        "password": "password",
        "preferredRegion": "Region1",
        "sslValidationDisabled": "true",
        "mockEnabled": "true"
      }
    }
  ],
  "sourceControl": {
    "type": "SWIFT",
    "clientId": "swift456",
    "containerName": "sharing",
    "fileFilterControl": {
      "type": "FLAG_FILE",
      "flagFileExtensionName": "touch"
    }
  },
  "targetControl": {
    "type": "SWIFT",
    "clientId": "swift456",
    "containerName": "sharing",
    "directory": "/team1-team2"
  }
}
```

## List available job specs

Following service request will list job specs available on Weave instance.

```html
http://localhost:8080/admin/job-spec/list
```

## Update a job spec

Following sample service request will update an existing job spec on Weave instance. 

Note, updating a job spec won't affect a running job associated with the job spec.

```html
PUT: http://localhost:8080/admin/job-spec/update
```

```json
{
{
  "type": "FT",
  "id": "ft-pilot",
  "dataSourceControls": [
    {
      "type": "SWIFT",
      "id": "swift456",
      "options": {
        "tenantId": "test",
        "tenantName": "test",
        "authUrl": "http://localhost:5000/v2.0/tokens",
        "username": "test",
        "password": "password",
        "preferredRegion": "Region1",
        "sslValidationDisabled": "true",
        "mockEnabled": "true"
      }
    }
  ],
  "sourceControl": {
    "type": "SWIFT",
    "clientId": "swift456",
    "containerName": "sharing",
    "fileFilterControl": {
      "type": "FLAG_FILE",
      "flagFileExtensionName": "touch"
    }
  },
  "targetControl": {
    "type": "SWIFT",
    "clientId": "swift456",
    "containerName": "sharing",
    "directory": "/team1-team3"
  }
}
```

## Delete a job spec

Following sample service request will delete an existing job spec on Weave instance.

Note, deleting a job spec won't affect a running job associated with the job spec, job will continue run until it ends.

```html
DELETE: http://localhost:8080/admin/job-spec/delete?id=ft-pilot
```