
This step was done after adding zookeeper clustering, but it depends on version of the branch that predates the zookeeper cluster manager. We do this because the zookeeper support is not in the maven public repo yet, and we want the master branch build to work.

The code for this is in this [branch](https://github.com/advantageous/vertx-node-ec2-eventbus-example/tree/adding-docker-support).



## Adding Docker Support Begin with the end in mind.

We want to be able to launch this service via Docker as follows:

#### Build and install docker instance
```sh
 $ gradle clean shadowJar buildDocker

```

#### Run docker instance
```sh
 $ docker run advantageous/vertx:1.0
```

#### Test the instance with curl 
```sh
$ echo $DOCKER_HOST
tcp://192.168.99.100:2376

$ curl http://192.168.99.100:5000/hello-world/?msg="rick"
Hello World! rick
```

## Setup docker on your dev box (assuming OSX, adjust accordingly)

There is an installation guide to [using docker on OSX](https://docs.docker.com/v1.8/installation/mac/).
You will need to [install the Docker Toolbox](https://www.docker.com/docker-toolbox), and run through some of the tutorial (even if you used boot2docker before as a lot has changed). Once you feel comfortable with building and deploying images for Docker come back here. 


## Add docker support to gradle

We will need to add the [gradle docker plugin](https://github.com/Transmode/gradle-docker).

```java
buildscript {
    repositories {
        mavenCentral()
        jcenter() //ADDED THIS
    }
    dependencies {
        classpath 'org.jetbrains.kotlin:kotlin-gradle-plugin:1.0.0-beta-4584'
        classpath 'se.transmode.gradle:gradle-docker:1.2' //ADDED THIS
    }
}

```

#### Use the docker plugin

#### Apply plugin
```java
apply plugin: 'docker'
```

#### Use plugin
```java
group 'advantageous' //changed this
version '1.0' //and this

docker {
    baseImage "vertx/vertx3-exec"
    maintainer 'Rick Hightower "richardhightowerATgmailDOTcom"'



}

```

#### Create build task to build and install docker
```java

task buildDocker(type: Docker) {

        tagVersion = System.getenv("BUILD_NUMBER") ?: project.version
        push = Boolean.getBoolean("docker.push")
        applicationName = project.applicationName

        addFile {
            from "${project.shadowJar.outputs.files.singleFile}"
            into "/opt/hello/"
        }
        exposePort 8080
        entryPoint = ["sh",  "-c"]
        defaultCommand = ["java -jar /opt/hello/${project.name}-${project.version}-fat.jar"]

}
```

The above will both create the `Dockerfile` and install docker in your local docker instance. It assumes `docker` is setup correctly on your build box. 


#### Contents of generated Dockerfile
```sh
cat ./build/docker/Dockerfile 
FROM vertx/vertx3-exec
MAINTAINER Rick Hightower "richardhightowerATgmailDOTcom"
ADD add_1.tar /
EXPOSE 8080
ENTRYPOINT ["sh", "-c"]
CMD ["java -jar /opt/hello/vertx-1.0-fat.jar"]
```


## Deploying to Mesos / Marathon

We setup a Mesos master and two Mesos Slaves with Marathon and Zookeeper all up in our private EC2 VPC using this [guide](https://open.mesosphere.com/getting-started/install/).
We also setup an DockerHub public organization called `advantageous`. 

This should work:

#### Forcing push to DockerHub
```sh
gradle -Ddocker.push=true clean shadowJar buildDocker
```

But instead it takes FOREVER. 


#### Forcing push to DockerHub

```sh
gradle  clean shadowJar buildDocker
docker push advantageous/vertx-node-eventbus-example
```

Note I changed the name of the Docker container from `vertx` to `vertx-node-eventbus-example`.

#### Deploying to Mesos / Marathon Create deploy file
```sh
 cat VertxNodeDocker.json 
{
  "container": {
    "type": "DOCKER",
    "docker": {
      "image": "advantageous/vertx-node-eventbus-example"
    }
  },
  "id": "myimage",
  "instances": 1,
  "cpus": 0.5,
  "mem": 512,
  "uris": [],
  "cmd": "while sleep 10; do date -u +%T; done"
}
```

#### Use curl to deploy Docker image you stored in DockerHub to Marathon/Mesos
```sh
curl -X POST -H "Content-Type: application/json" http://10.0.0.148:8080/v2/apps -d@VertxNodeDocker.json
```

