### Preparation
#### Setup Docker environment in your computer
- install Docker Desktop on your computer

- Sign up Docker Hub at http://hub.docker.com/signup

- Log into Docker hub from terminal CLI of your computer

```shell
docker login
```

#### Setup Couchbase Cluster in your computer
- start a Couchbase Docker container
```shell
docker run -d --name db -p 8091-8094:8091-8094 -p 11210:11210 couchbase
```

- access Couchbase admin console from browser
```html
https://localhost:8091
```

- following instructions to Setup New Cluster
  - make Cluster name as: **test**

- load sample Bucket: **beer-sample**

- add New User: **user**/**password**, and grant the user full accesses to bucket： **beer-sample**

- start a Weave Docker container
```shell
docker container run -it -p 8080:8080 aftersound/weave:bundled-0.0.1-SNAPSHOT --name weave-bundled
```