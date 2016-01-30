If we are going to have a distributed application, we need a way to see the logs. Searchable logging is essential to using Docker and Mesos effectively, and is also essential for microserivce architecture. It is the monitoring that makes distributed computing not suck as much. 

Let's setup [ELK](https://www.digitalocean.com/community/tutorials/how-to-install-elasticsearch-1-7-logstash-1-5-and-kibana-4-1-elk-stack-on-ubuntu-14-04). ELK is logstash, Kibana, and ElasticSearch.

Following the instructions for the ELK setup, you need to monitor the log files of the Mesos master server (or servers for your production environment).

Follow those instructions to setup an ELK server. 

Once you follow the [ELK install instructions](https://www.digitalocean.com/community/tutorials/how-to-install-elasticsearch-1-7-logstash-1-5-and-kibana-4-1-elk-stack-on-ubuntu-14-04) then add this for our Java microservices.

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

In the Java world, we need to add the jar file that plugins into Logback and sends the log files to LogStash.

#### build.gradle
```

dependencies {
    compile "io.vertx:vertx-core:3.2.0"
    compile 'ch.qos.logback:logback-core:1.1.3'
    compile 'ch.qos.logback:logback-classic:1.1.3'
    compile 'net.logstash.logback:logstash-logback-encoder:4.6' // <------- NEW
    compile 'org.slf4j:slf4j-api:1.7.12'
    testCompile group: 'junit', name: 'junit', version: '4.11'
}
```


Note we added `net.logstash.logback:logstash-logback-encoder:4.6` to the dependencies.

Next we configure the logback.xml file to the mix.

#### logback.xml
```xml
<configuration>

    <appender name="stash" class="net.logstash.logback.appender.LogstashTcpSocketAppender">
        <destination>10.0.0.62:4560</destination>

        <!-- encoder is required -->
        <encoder class="net.logstash.logback.encoder.LogstashEncoder" />
        <keepAliveDuration>5 minutes</keepAliveDuration>
    </appender>

    <appender name="STDOUT" class="ch.qos.logback.core.ConsoleAppender">
        <encoder>
            <pattern>%d{HH:mm:ss.SSS} [%thread] %-5level %logger{36} - %msg%n</pattern>
        </encoder>
    </appender>

    <root level="DEBUG">
        <appender-ref ref="STDOUT"/>
        <appender-ref ref="stash" />
    </root>
</configuration>
```

Notice we added the `stash` appender to use the `LogstashEncoder`.
Now use logging as you normally would.

#### Using logging
```java
package com.github.vertx.node.example;

import io.vertx.core.AsyncResult;
import io.vertx.core.Future;
import io.vertx.core.Handler;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;


public class HelloWorldServiceImpl implements HelloWorldServiceInterface {
    private final Logger logger = LoggerFactory.getLogger(HelloWorldServiceImpl.class);


    @Override
    public void hello(final String message, final Handler<AsyncResult<String>> resultHandler) {


        logger.info("HelloWorldServiceImpl hello was called {}", message);
        resultHandler.handle(Future.succeededFuture("Hello World! " + message));

    }

    @Override
    public void close() {

    }
}

```

The source code for this step is in this [branch](https://github.com/advantageous/vertx-node-ec2-eventbus-example/tree/adding-elk-support).

