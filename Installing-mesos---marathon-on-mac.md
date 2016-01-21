

https://mesosphere.com/blog/2014/07/07/installing-mesos-on-your-mac-with-homebrew/

https://dw8zztroqvu2r.cloudfront.net/docs/getting-started/developer/brew-install/

https://mesosphere.github.io/marathon/docs/

https://dw8zztroqvu2r.cloudfront.net/docs/tutorials/launch-docker-container-on-mesosphere/


#### Testing with Docker.json
```
{
  "container": {
    "type": "DOCKER",
    "docker": {
      "image": "libmesos/ubuntu"
    }
  },
  "id": "ubuntu",
  "instances": 1,
  "cpus": 0.5,
  "mem": 512,
  "uris": [],
  "cmd": "while sleep 10; do date -u +%T; done"
}
```

```sh
 curl -X POST -H "Content-Type: application/json" http://localhost:8080/v2/apps -d@Docker.json
```

You should see the app deployed to Marathon.

http://localhost:8080/ui/#/apps


#### Installing Docker Tools to build images on OSX

https://docs.docker.com/v1.8/installation/mac/

Install Docker Toolbox

https://www.docker.com/docker-toolbox


docker is configured to use the default machine with IP 192.168.99.100
For help getting started, check out the docs at https://docs.docker.com

Run the docker quick start shell.

```sh
To generate this message, Docker took the following steps:
 1. The Docker client contacted the Docker daemon.
 2. The Docker daemon pulled the "hello-world" image from the Docker Hub.
 3. The Docker daemon created a new container from that image which runs the
    executable that produces the output you are currently reading.
 4. The Docker daemon streamed that output to the Docker client, which sent it
    to your terminal.

To try something more ambitious, you can run an Ubuntu container with:
 $ docker run -it ubuntu bash

Share images, automate workflows, and more with a free Docker Hub account:
 https://hub.docker.com

For more examples and ideas, visit:
 https://docs.docker.com/userguide/
```

We plan on using artifactory to deploy docker images.

https://www.jfrog.com/confluence/display/RTF/Docker+Repositories

For now just to test things out, I setup a repo in docker hub.

https://hub.docker.com/r/advantageous/advantageous/

Configure shell commands with this.

```sh
eval "$(docker-machine env default)"
```