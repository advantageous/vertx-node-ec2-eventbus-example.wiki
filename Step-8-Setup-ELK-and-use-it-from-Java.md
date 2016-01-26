If we are going to have a distributed application, we need a way to see the logs.
Let's setup [ELK](https://www.digitalocean.com/community/tutorials/how-to-install-elasticsearch-1-7-logstash-1-5-and-kibana-4-1-elk-stack-on-ubuntu-14-04). ELK is logstash, Kibana, and ElasticSearch.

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
sudo apt-get -y install nginx apache2-utils
## Create an admin user, called "logging-admin" to access web interface Enter a password at the prompt. 
sudo htpasswd -c /etc/nginx/htpasswd.users logging-admin

## Edit /etc/nginx/sites-available/default
```

#### /etc/nginx/sites-available/default
```sh
$ cat /etc/nginx/sites-available/default 
server {
    listen 80;

    auth_basic "Restricted Access";
    auth_basic_user_file /etc/nginx/htpasswd.users;

    location / {
        proxy_pass http://localhost:5601;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;        
    }
}
```
#### Start NGINX
```
sudo service nginx restart
```

## Installing LogStash

#### Install logstash
```sh
## Add logstash source list
echo 'deb http://packages.elasticsearch.org/logstash/1.5/debian stable main' | sudo tee /etc/apt/sources.list.d/logstash.list
## Update your apt package database
sudo apt-get update
## Install Logstash 
sudo apt-get -y install logstash
```

Setup SSL

```

subjectAltName = IP: 10.0.0.195                


```

See [Setting up the ELK stack](https://www.digitalocean.com/community/tutorials/how-to-install-elasticsearch-1-7-logstash-1-5-and-kibana-4-1-elk-stack-on-ubuntu-14-04) for more details on setting up SSL or any of the ELK steps.

#### Creating cert key
```sh
sudo mkdir -p /etc/pki/tls
cd /etc/pki/tls
sudo openssl req -config /etc/ssl/openssl.cnf -x509 -days 3650 -batch -nodes -newkey rsa:2048 -keyout private/logstash-forwarder.key -out certs/logstash-forwarder.crt
```

Configure logstash
#### /etc/logstash/conf.d/01-lumberjack-input.conf
```
input {
  lumberjack {
    port => 5043
    type => "logs"
    ssl_certificate => "/etc/pki/tls/certs/logstash-forwarder.crt"
    ssl_key => "/etc/pki/tls/private/logstash-forwarder.key"
  }
}


```

#### /etc/logstash/conf.d/10-syslog.conf
```sh
filter {
  if [type] == "syslog" {
    grok {
      match => { "message" => "%{SYSLOGTIMESTAMP:syslog_timestamp} %{SYSLOGHOST:syslog_hostname} %{DATA:syslog_program}(?:\[%{POSINT:syslog_pid}\])?: %{GREEDYDATA:syslog_message}" }
      add_field => [ "received_at", "%{@timestamp}" ]
      add_field => [ "received_from", "%{host}" ]
    }
    syslog_pri { }
    date {
      match => [ "syslog_timestamp", "MMM  d HH:mm:ss", "MMM dd HH:mm:ss" ]
    }
  }
}
```

#### /etc/logstash/conf.d/30-lumberjack-output.conf
```sh
output {
  elasticsearch { host => localhost }
  stdout { codec => rubydebug }
}
```

#### Restart logstash
```
sudo service logstash restart
```

#### Setup logging on mesos master / slave copy the forwarder cert 
```
## Copy to master
scp -i ec2_pem.pem /etc/pki/tls/certs/logstash-forwarder.crt ubuntu@10.0.0.148:/tmp
## Copy to slave 1
scp -i ec2_pem.pem /etc/pki/tls/certs/logstash-forwarder.crt ubuntu@10.0.0.188:/tmp
## Copy to slave 2
scp -i ec2_pem.pem /etc/pki/tls/certs/logstash-forwarder.crt ubuntu@10.0.0.25:/tmp

```

In this example ELK is 10.0.0.195.

## Installing Logstash Forwarder on Mesos Master and Slaves

#### Install Logstash Forwarder Package

```
## Add Logstash Forwarder source list:
echo 'deb http://packages.elastic.co/logstashforwarder/debian stable main' | sudo tee /etc/apt/sources.list.d/logstashforwarder.list
## Install key
wget -qO - https://packages.elastic.co/GPG-KEY-elasticsearch | sudo apt-key add -
## Update then install the Logstash Forwarder package
sudo apt-get update
sudo apt-get -y install logstash-forwarder

```


#### Move certs you copied from ELK machine to these servers.
```sh
sudo mkdir -p /etc/pki/tls/certs
sudo cp /tmp/logstash-forwarder.crt /etc/pki/tls/certs/
```

Modify the `/etc/logstash-forwarder.conf` to add the ELK server (10.0.0.195 for this example) so that the logstash forwarder knows where to send the logs.

#### 
```
{
  # The network section covers network configuration :)
  "network": {
    "servers": [ "10.0.0.195:5043" ],
    "ssl ca": "/etc/pki/tls/certs/logstash-forwarder.crt",
    "timeout": 15
  },

  # The list of files configurations
  "files": [
    {
      "paths": [
        "/var/log/syslog",
        "/var/log/auth.log",
        "/var/log/mesos/*",
        "/var/log/zookeeper/*"
       ],
      "fields": { "type": "syslog" }
    }

```

#### Then restart logstash forwarder
```
sudo service logstash-forwarder restart
```

You will need to do this for all four. 