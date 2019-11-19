This wiki documents how to manage service schema libraries using built-in administration management services, simply focuses on how to do it on single Weave instance at http://localhost:8080.

A service schema library
- typically contains only POJO classes
- will be referenced by one or more virtualized micro-services

Schema libraries are expected to be hosted on repository, typically Maven repository. So let's assume there is a Sonatype Nexus Repository at http://localhost:8081/nexus which has service extension libraries.

**Note**  
Install/uninstall service schema libraries will require Weave instance restart to make the change effective.

## Install a service schema library

**target extension library**  
groupId: io.aftersound.weave
artifactId: weave-schema-sample
version: 0.0.1-SNAPSHOT

Following service request will install target service schema library on Weave instance if it's not already installed.

```html
http://localhost:8080/admin/service/schema/install?repository=maven://localhost:8081/nexus/content/repositories/snapshots/&groupId=io.aftersound.weave&artifactId=weave-schema-sample&version=0.0.1-SNAPSHOT
```

## List installed service schema libraries

Following service request will list schema libraries installed on Weave instance.

```html
http://localhost:8080/admin/service/schema/list
```

The service also supports 3 optional query parameters for filtering.
- groupId
- artifactId
- version

## Uninstall a service schema library

**target extension library**  
- groupId: io.aftersound.weave  
- artifactId: weave-schema-sample  
- version: 0.0.1-SNAPSHOT  

Following service request will uninstall target service schema library from Weave instance.

```html
http://localhost:8080/admin/service/schema/uninstall?groupId=io.aftersound.weave&artifactId=weave-schema-library&version=0.0.1-SNAPSHOT
```