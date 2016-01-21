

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



