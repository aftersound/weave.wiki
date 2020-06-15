
# What is Weave

A Java-based Declarative Micro-service and Job Framework, mainly targeting engineering productivity and efficiency in big data area, regarding building and operating 
* data processing jobs
* data loader jobs
* micro-services

Weave provides 2 core features,

- micro-service virtualization
- declarative job

# Frameworks and CAP Component Structure
Weave has 2 independent frameworks, each built on top of an extensible component structure: [{CONTROL, ACTOR, PRODUCT}](https://aftersound.github.io/weave/control-actor-product-component-structure) (let's called CAP from
now on).

- [Weave Service Framework](https://aftersound.github.io/weave/micro-service-virtualization-over-cap-closer-look), which enables micro-service virtualization
- Weave Batch Job Framework, which supports declarative jobs

Each framework has a minimalist core, which is formed by stitching a set of CAP cores (or extension points). Neither provides any functionality, with designed expectation that actual functionality would be provided by installed components which implement/extend those CAP cores.

# Extension Points

Weave defines a set of core concepts in form of CAP. Typically, each of these trinities is defined as interface/abstract classes and naturally is an extension point. All the controls associated these core concepts and their implementations make Weave highly declarative (configuration-driven or metadata driven).

Below are the list if extension points, you could follow the links to see what each extension point is designed for and how to develop component implementing the extension point.

* Common Extension Points
  * [{ Endpoint, DataClientFactory, DataClient }](https://aftersound.github.io/weave/extension-point-data-client-factory)  
  * [{ DataFormatControl, DataFormat, Serializer/Deserializer }](https://aftersound.github.io/weave/extension-point-data-format)

* Service Specific Extension Points
  * [{ ExecutionControl, ServiceExecutor, Response }](https://aftersound.github.io/weave/extension-point-service-executor)  
  * [{ ParamFields, ParameterProcessor, ParamValueHolders }](https://aftersound.github.io/weave/extension-point-parameter-processor)  
  * [{ Validation, Validator, Messages }](https://aftersound.github.io/weave/extension-point-param-validator)  
  * [{ DeriveControl, Deriver, List }](https://aftersound.github.io/weave/extension-point-param-deriver)  
  * [{ CacheControl, CacheFactory, Cache }](https://aftersound.github.io/weave/extension-point-cache-factory)  
  * [{ KeyControl, KeyGenerator, Key }](https://aftersound.github.io/weave/extension-point-key-generator)  
  * [{ AuthenticationControl, Authenticator, Authencation }](https://aftersound.github.io/weave/extension-point-authenticator)  
  * [{ AuthorizationControl, Authorizer, Authorization }](https://aftersound.github.io/weave/extension-point-authorizer)  

* Batch Specific Extension Points
  * [{ JobSpec, JobWorker, VOID }](https://aftersound.github.io/weave/extension-point-job-worker)  
  * [{ FileHandlingControl, FileHandler, VOID }](https://aftersound.github.io/weave/extension-point-file-handler)  
  * [{ FileFilterControl, FileFilter, VOID }](https://aftersound.github.io/weave/extension-point-file-filter)  

# Managed Extensions

Weave has a set of managed extension components, its source is available at [weave-managed-extension](https://github.com/aftersound/weave-managed-extensions).

# Weave Deployment

A Weave deployment can have a several, tens, hundreds, even thousands of Weave instances, and each Weave deployment can have its own unique sets of extension components, virtualized micro-services and declared jobs.

## Docker Images

Latest build of Docker image is available at [Docker Hub](https://hub.docker.com/r/aftersound/weave). 