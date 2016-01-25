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

#### Configure it

