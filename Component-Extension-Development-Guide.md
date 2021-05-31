## Quick Overview

### Definition

{ Config, ComponentFactory, Object }

### Diagram

![](https://aftersound.github.io/weave/diagrams/WEAVE-EXTENSION-POINT-COMPONENT-FACTORY.png)

### Extension Category Name

component-factory

### META-INF Template

META-INF/weave/extensions.json

```json
[
  {
    "baseType": "io.aftersound.weave.component.ComponentFactory",
    "types": [
      "ComponentFactory.implementation"
    ]
  }
}
```

### Applicable Scope

- services
- data processing jobs and pipelines

### Description

This extension point allows new types of components, such as those could connect with database/data storage systems, to be supported. 

- ComponentConfig, contains parameters for ComponentFactory to create a component
- ComponentFactory, acts on ComponentConfig and creates component
- Component, a component created by ComponentFactory 

## Component Development Guide

Assume you'd like to make Weave to support a new type of data storage or database, called MyDB, and you want to create 
a component for that, here is how.

- start a Java project or use your existing project and create a new module
- include following 2 dependencies with scope *provided*, together with MyDB client SDK, in the pom of the module. Also 
make sure the pom asks for packaging jar with dependencies.

```xml
<groupId>io.xyz</groupId>
<artifactId>client-mydb</artifactId>
<version>1.0.0</version>

<dependencies>
    <dependency>
        <groupId>io.aftersound.weave</groupId>
        <artifactId>component-core</artifactId>
        <version>${weave.version}</version>
        <scope>provided</scope>
    </dependency>
    <dependency>
        <groupId>io.aftersound.weave</groupId>
        <artifactId>misc</artifactId>
        <version>${weave.version}</version>
        <scope>provided</scope>
    </dependency>
    <dependency>
        <groupId>mydb</groupId>
        <artifactId>mydbsdk</artifactId>
        <version>${mydbsdk.version}</version>
    </dependency>
</dependencies>
```

- create a class which extends ComponentFactory, together with facility classes

```java
package io.xyz.mydb;

import io.aftersound.weave.common.NamedType;
import io.aftersound.weave.dataclient.DataClientFactory;
import io.aftersound.weave.dataclient.DataClientRegistry;
import io.aftersound.weave.dataclient.Endpoint;
import MyDBClient;

public class MyDBClientFactory extends ComponentFactory<MyDBClient> {
    
    // Must be included
    public static final NamedType<Endpoint> COMPANION_CONTROL_TYPE = NamedType.of(
        "MyDB",
        SimpleComponentConfig.class
    );
    
    public static final NamedType<Object> COMPANION_PRODUCT_TYPE = NamedType.of(
        "MyDB", 
        MyDBClient.class
    );
    
    public MyDBClientFactory(ComponentRegistry componentRegistry) {
        super(componentRegistry);
    }
    
    @Override
    protected MyDBClient createComponent(ComponentConfig componentConfig) {
        SimpleComponentConfig scc = (SimpleComponentConfig) componentConfig;
        // create MyDBClient with given options in scc
    }
    
    @Override
    protected void destroyComponent(MyDBClient client) {
        // shut down client
    }
    
}
```

- include a Weave extensions.json file under resources/META-INF/weave

```json
[
  {
    "baseType": "io.aftersound.weave.component.ComponentFactory",
    "types": [
      "io.xyz.mydb.MyDBClientFactory"
    ]
  }
]
```
- compile, test, package, install, and deploy. Your component is ready to be installed into Weave deployment for 
integration test.
- install the component in Weave deployment for integration test purpose , and restart all Weave instances which have 
the component installed.
- if you want service runtime of Weave deployment to connect to a MyDB cluster, use data client config management service
to create a config.

```html
POST: http://WEAVE_INSTANCE:PORT/admin/data-client-config/create  
```

```json
{
  "type": "MyDB",
  "id": "mydb-client-123",
  "options": {
    "servers": "host1:port,host2:port",
  }
}
```
- Once Weave service runtime sees this config and it'll call MyDBClientFactory to create an instance of MyDBClient 
and place it into ClientRegistry. Any ServiceExecutor which understands MyDBClient can get hold of the instance of 
MyDBClient by following code.

```java
ClientRegistry dataClientRegistry = managedResources.getResource(
    ClientRegistry.class.getName(), 
    ClientRegistry.class
);

// assume ExecutionControl.myDBClientId is defined for this imagined ExecutionControl
MyDBClient client = dataClientRegistry.getClient(executionControl.getMyDBClientId());
```

- once tested, it's good to install it in production Weave deployment