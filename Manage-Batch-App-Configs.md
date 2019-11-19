This wiki documents how to manage batch app configs using built-in administration management services, simply focuses on how to do it on single Weave instance at http://localhost:8080.

A batch app config is largely a set of configurations which tells batch framework runtime what kind of extensions should be included for job runs.

Below description might better explain the role of batch app config. 
- while one Weave instance has one and only one instance of Service Framework runtime, same Weave instance might have several Batch Framework runtime(s) or have 0. Batch Framework runtime is short-lived, always associated with a job run, it starts just before job starts and ends right after job ends. A job runs on a on-command basis, so is Batch Frame work runtime.
- one Weave instance can have several batch app configs.
- one Batch App Config can be referenced by as many as job runs.
- one Weave instance can have as many Job Spec(s) as possible. 
- a command to run a job must have a Batch App Config and a Job Spec. Specified Batch App Config is used to initialize a Batch Framework runtime for expected job, specified Job Spec gives instructions to Batch Framework runtime to interact with different batch extensions to fulfill the job.

## Create a batch app config

Following sample service request will create a Batch App Config on Weave instance.

```html
POST: http://localhost:8080/admin/batch-app-config/create
```

BODY

```json
{
  "id": "file-transfer-app-config",
  "config": {
    "springDataSourceConfig": {
      "spring.datasource.driver-class-name": "org.mariadb.jdbc.Driver",
      "spring.datasource.url": "jdbc:mysql://10.224.61.195:3306/springcloud",
      "spring.datasource.username": "root",
      "spring.datasource.password": "password"
    },
    "jsonSpecTypes": [
      "io.aftersound.weave.batch.jobspec.ft.FTJobSpec"
    ],
    "dataSourceControlTypes": [
      "io.aftersound.weave.batch.hdfs.HDFSDataSourceControl",
      "io.aftersound.weave.batch.knox.KnoxDataSourceControl",
      "io.aftersound.weave.batch.swift.SwiftDataSourceControl"
    ],
    "extractControlTypes": [],
    "transformControlTypes": [],
    "loadControlTypes": [],
    "dataClientFactoryTypes": [
      "io.aftersound.weave.hdfs.FileSystemFactory",
      "io.aftersound.weave.knox.KnoxSessionFactory",
      "io.aftersound.weave.swift.SwiftAccountFactory"
    ],
    "fileHandlerTypes": [
      "io.aftersound.weave.hdfs.HDFSFileHandler",
      "io.aftersound.weave.knox.KnoxFileHandler",
      "io.aftersound.weave.swift.SwiftFileHandler"
    ],
    "fileFilterTypes": [
      "io.aftersound.weave.filehandler.FlagFileBasedFileFilter"
    ]
  }
}
```

## List all batch app configs

Following service request will list batch app configs on Weave instance.

```html
GET: http://localhost:8080/admin/batch-app-config/list
```

## Update a batch app config

Following sample service request will update an existing batch app config.

```html
PUT: http://localhost:8080/admin/batch-app-config/update
```

BODY

```json
{
  "id": "file-transfer-app-config",
  "config": {
    "springDataSourceConfig": {
      "spring.datasource.driver-class-name": "org.mariadb.jdbc.Driver",
      "spring.datasource.url": "jdbc:mysql://10.22.33.44:3306/springcloud",
      "spring.datasource.username": "weave",
      "spring.datasource.password": "@$7862342"
    },
    "jsonSpecTypes": [
      "io.aftersound.weave.batch.jobspec.ft.FTJobSpec"
    ],
    "dataSourceControlTypes": [
      "io.aftersound.weave.batch.hdfs.HDFSDataSourceControl",
      "io.aftersound.weave.batch.knox.KnoxDataSourceControl",
      "io.aftersound.weave.batch.swift.SwiftDataSourceControl"
    ],
    "extractControlTypes": [],
    "transformControlTypes": [],
    "loadControlTypes": [],
    "dataClientFactoryTypes": [
      "io.aftersound.weave.hdfs.FileSystemFactory",
      "io.aftersound.weave.knox.KnoxSessionFactory",
      "io.aftersound.weave.swift.SwiftAccountFactory"
    ],
    "fileHandlerTypes": [
      "io.aftersound.weave.hdfs.HDFSFileHandler",
      "io.aftersound.weave.knox.KnoxFileHandler",
      "io.aftersound.weave.swift.SwiftFileHandler"
    ],
    "fileFilterTypes": [
      "io.aftersound.weave.filehandler.FlagFileBasedFileFilter"
    ]
  }
}
```

## Delete a batch app config

Following sample service request will remove an existing batch app config.

```html
DELETE: http://localhost:8080/admin/batch-app-config/delete?id=file-transfer-app-config
```