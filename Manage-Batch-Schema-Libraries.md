This wiki documents how to manage batch schema libraries using built-in administration management services, simply focuses on how to do it on single Weave instance at http://localhost:8080.

A batch schema library
- typically contains only POJO classes
- will be referenced by declarative jobs

Schema libraries are expected to be hosted on repository, typically Maven repository. So let's assume there is a Sonatype Nexus Repository at http://localhost:8081/nexus which has service extension libraries.

Differently from service schema libraries, install/uninstall batch schema libraries do not require Weave instance restart.

## Install a batch schema library

**target extension library**  
groupId: io.aftersound.weave
artifactId: weave-schema-sample
version: 0.0.1-SNAPSHOT

Following service request will make schema library available on Nexus repository installed on Weave instance.

```html
http://localhost:8080/admin/batch/schema/install?repository=maven://localhost:8081/nexus/content/repositories/snapshots/&groupId=io.aftersound.weave&artifactId=weave-schema-sample&version=0.0.1-SNAPSHOT
```

## List installed batch schema libraries

Following service request will list batch schema libraries installed on Weave instance.

```html
http://localhost:8080/admin/batch/schema/list
```

The service also supports 3 optional query parameters for filtering.
- groupId
- artifactId
- version

## Uninstall a batch schema library

**target extension library**  
- groupId: io.aftersound.weave  
- artifactId: weave-schema-sample  
- version: 0.0.1-SNAPSHOT  

Following service request will uninstall target batch schema library from Weave instance.

```html
http://localhost:8080/admin/batch/schema/uninstall?groupId=io.aftersound.weave&artifactId=weave-schema-library&version=0.0.1-SNAPSHOT
```