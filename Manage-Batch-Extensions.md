This wiki documents how to manage batch extensions using built-in administration management services, simply focuses on how to do it on single Weave instance at http://localhost:8080.

Batch extension libraries are expected to be hosted on repository, typically Maven repository. So let's assume there is a Sonatype Nexus Repository at http://localhost:8081/nexus which has needed batch extension libraries.

## Install a batch extension

**target extension library**  
- groupId: io.aftersound.weave
- artifactId: weave-dataclient-hdfs
- version: 0.0.1-SNAPSHOT

Following service request will make extension library available on Nexus repository installed on Weave instance.

```html
http://localhost:8080/admin/batch/extension/install?repository=maven://localhost:8081/nexus/content/repositories/snapshots/&groupId=io.aftersound.weave&artifactId=weave-dataclient-hdfs&version=0.0.1-SNAPSHOT
```

A Jar library which doesn't contain expected Weave batch extension(s) won't be installed.

## List installed batch extensions

Following service request will list extension libraries installed on Weave instance.

```html
http://localhost:8080/admin/batch/extension/list
```

The service also supports 3 optional query parameters for filtering.
- groupId
- artifactId
- version

## Uninstall a batch extension

**target extension library**  
groupId: io.aftersound.weave
artifactId: weave-dataclient-hdfs
version: 0.0.1-SNAPSHOT

Following service request will uninstall target extension library from Weave instance.

```html
http://localhost:8080/admin/batch/extension/uninstall?groupId=io.aftersound.weave&artifactId=weave-dataclient-hdfs&version=0.0.1-SNAPSHOT
```