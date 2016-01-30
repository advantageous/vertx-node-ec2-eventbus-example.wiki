If we are going to have a distributed application, we need a way to see the logs.
Let's setup [ELK](https://www.digitalocean.com/community/tutorials/how-to-install-elasticsearch-1-7-logstash-1-5-and-kibana-4-1-elk-stack-on-ubuntu-14-04). ELK is logstash, Kibana, and ElasticSearch.

Follow those instructions to setup an ELK server.

Once you follow the [ELK install instructions](https://www.digitalocean.com/community/tutorials/how-to-install-elasticsearch-1-7-logstash-1-5-and-kibana-4-1-elk-stack-on-ubuntu-14-04) then add this for our Java servers.

#### Config for logback to send messages.
```sh
cat /etc/logstash/conf.d/02-tcp-input.conf 
input {
    tcp {
        port => 4560
        codec => json_lines
    }
}

```

Then restart logstash.

```sh
sudo service logstash restart
```

## Java setup.


Now we will use the LogStashEncoder for [Logback](http://logback.qos.ch/) using these [instructions](https://github.com/logstash/logstash-logback-encoder). 
