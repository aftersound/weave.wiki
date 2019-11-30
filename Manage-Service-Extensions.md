This wiki documents how to manage service extensions using built-in administration management services, simply focuses on how to do it on single Weave instance at  

- http://localhost:8080.

Service extension libraries are expected to be hosted on repository, typically Maven repository. So let's assume there is a Sonatype Nexus Repository at  

- https://oss.sonatype.org/content/repositories/snapshots/  

which has service extension libraries.

## Install a service extension

**target extension library**  
- groupId: **io.aftersound.weave**
- artifactId: **weave-security-demo**
- version: **0.0.1-SNAPSHOT**

Following service request will make extension library available on Nexus repository installed on Weave instance.

```html
http://localhost:8080/admin/service/extension/install?repository=mavens://oss.sonatype.org/content/repositories/snapshots/&groupId=io.aftersound.weave&artifactId=weave-security-demo&version=0.0.1-SNAPSHOT
```

A Jar library which doesn't contain expected Weave service extension(s) won't be installed.

## List installed service extensions

Following service request will list extension libraries installed on Weave instance.

```html
http://localhost:8080/admin/service/extension/list
```

The service also supports 3 optional query parameters for filtering.
- groupId
- artifactId
- version

## Uninstall a service extension

**target extension library**  
groupId: **io.aftersound.weave**  
artifactId: **weave-security-demo**  
version: **0.0.1-SNAPSHOT**  

Following service request will uninstall target extension library from Weave instance.

```html
http://localhost:8080/admin/service/extension/uninstall?groupId=io.aftersound.weave&artifactId=weave-security-demo&version=0.0.1-SNAPSHOT
```