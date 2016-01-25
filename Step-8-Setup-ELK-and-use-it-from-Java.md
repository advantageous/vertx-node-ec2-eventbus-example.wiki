If we are going to have a distributed application, we need a way to see the logs.
Let's setup [ELK](https://www.digitalocean.com/community/tutorials/how-to-install-elasticsearch-logstash-and-kibana-elk-stack-on-ubuntu-14-04). ELK is logstash, Kibana, and ElasticSearch.

We are going to use:


* Logstash: Processes incoming logs
* Elasticsearch: Stores all of the logs
* Kibana: For searching and visualizing logs
* Filebeat: Installed on Mesos slaves and masters so that they send their logs to Logstash
* Logback: slf4j implementation that supports sending logs to Logstash

