If we are going to have a distributed application, we need a way to see the logs.
Let's setup [ELK](https://www.digitalocean.com/community/tutorials/how-to-install-elasticsearch-logstash-and-kibana-elk-stack-on-ubuntu-14-04). ELK is logstash, Kibana, and ElasticSearch.

We are going to use:


* Logstash: Processes incoming logs
* Elasticsearch: Stores all of the logs
* Kibana: For searching and visualizing logs
* Filebeat: Installed on Mesos slaves and masters so that they send their logs to Logstash
* Logback: slf4j implementation that supports sending logs to Logstash


## Install Java

```sh
sudo add-apt-repository -y ppa:webupd8team/java
sudo apt-get update
sudo apt-get -y install oracle-java8-installer
```

## Install Elasticsearch

```sh
## Add key
wget -qO - https://packages.elastic.co/GPG-KEY-elasticsearch | sudo apt-key add -
## Add source list to apt
echo "deb http://packages.elastic.co/elasticsearch/2.x/debian stable main" | sudo tee -a /etc/apt/sources.list.d/elasticsearch-2.x.list
## Update apt
sudo apt-get update
## install elastic search
sudo apt-get -y install elasticsearch
```

Configure it.

#### Configure it modify /etc/elasticsearch.yml to bind to localhost
```
### edit elasticsearch.yml
network.host: localhost
```


Start elasticsearch.

#### start elastic search.
```sh
$ sudo service elasticsearch restart
```

## Installing Kibana

#### Grab kibana
```sh
## Add to source list
echo 'deb http://packages.elastic.co/kibana/4.1/debian stable main' | sudo tee /etc/apt/sources.list.d/kibana.list
## Update apt-get
sudo apt-get update
## Install it
sudo apt-get -y install kibana

```

#### Configure Kibana
```
## Edit  /opt/kibana/config/kibana.yml
# The host to bind the server to.
host: "localhost"

```

#### Start Kibana
```sh
sudo service kibana start
```

##Setup NGINX reverse proxy

```sh
## Install Nginx and Apache2-utils:
sudo apt-get install nginx apache2-utils
## Create an admin user, called "logging-admin" to access web interface Enter a password at the prompt. 
sudo htpasswd -c /etc/nginx/htpasswd.users logging-admin

## Edit /etc/nginx/sites-available/default
```
