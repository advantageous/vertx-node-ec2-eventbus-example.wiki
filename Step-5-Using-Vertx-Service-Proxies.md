When you compose a vert.x application, you may want to divvy your applications into services. Using the event bus to do this, forces us to write tons of boilerplate code. In Vertx 3, you can instead use service proxies, which allow you to create code that looks more like a service and less like tons of callback registry with the event bus. This is the main reason they created Vertx service proxies so that you could easily create services that were invokable via the event bus that can be exposed to other JVM languages, Browsers or Node.js. You can read more about that in the [vert.x docs on service proxies](http://vertx.io/docs/vertx-service-proxy/).


With Verx Service proxies, you define a Java interface containing methods following the async pattern using Vertx `Handler` interface, and the common types which are listed on the home page of our wiki and in the vertx docs. 

Vertx will use the event bus to invoke our service and get the response back. Vertx will also code generate clients in whatever language you want. All you have to do is include the corresponding artifact [vertx-lang](http://search.maven.org/#search%7Cga%7C2%7C%22vertx-lang-%22), and Vertx will generated the client stubs for that language.

Supported languages:
* vertx-lang-ceylon Ceylon (supported by vertx team)
* vertx-lang-ruby Ruby (supported by vertx team)
* vertx-lang-js ***JavaScript*** (supported by vertx team)
* vertx-lang-groovy Groovy (supported by vertx team)
* vertx-lang-java Java (supported by vertx team)
* vertx-lang-jruby JRuby (supported by vertx team)
* [Kotlin support](https://github.com/cy6erGn0m/vertx3-lang-kotlin) 
* More languages are listed [Vertx awesome](https://github.com/vert-x3/vertx-awesome)


## Adding service proxy

#### Add new dependencies to build.gradle
```java
dependencies {
    compile "io.vertx:vertx-core:3.2.0"
    compile 'ch.qos.logback:logback-core:1.1.3'
    compile 'ch.qos.logback:logback-classic:1.1.3'
    compile 'org.slf4j:slf4j-api:1.7.12'
    compile 'org.jetbrains.kotlin:kotlin-stdlib:1.0.0-beta-4584'
    compile 'io.vertx:vertx-tcp-eventbus-bridge:3.2.0'
    compile 'io.vertx:vertx-web:3.2.0'
    compile 'io.vertx:vertx-service-proxy:3.2.0' //NEW Vertx Proxy code
    compile 'io.vertx:vertx-lang-js:3.2.0'       //NEW FOR JS code gen
    compile 'io.vertx:vertx-codegen:3.2.0'       //NEW Vertx code gen
    testCompile group: 'junit', name: 'junit', version: '4.11'
}
```

Next we need to add the vertx proxy generation support to gradle.



#### Add new sourceset for generated code to build.gradle

```java
sourceSets {
    generated{
        java.srcDir "${projectDir}/src/generated/java"
    }
}

```


#### Create new gradle task to generate Java proxy code to build.gradle
task generateProxies(type: JavaCompile, group: 'build', description: 'Generates the Vertx proxies') {
    source = sourceSets.main.java // input source set
    classpath = configurations.compile //+ configurations.vertx // add processor module to classpath
    // specify javac arguments
    options.compilerArgs = [
            "-proc:only",
            "-processor", "io.vertx.codegen.CodeGenProcessor", // vertx processor here
            "-AoutputDirectory=${projectDir}/src/main"
    ]
    // specify output of generated code
    destinationDir = file("${projectDir}/src/generated/java")
}

#### Update the compileJava built-in task to call generateProxies task in build.gradle
```java
compileJava{
    dependsOn(generateProxies)
    source    += sourceSets.generated.java
    // specify javac arguments
    options.compilerArgs = [
            "-Acodetrans.output=${projectDir}/src/main"
    ]
}
```

In the java compile we added compilerArgs which will kick off the JS code generation. 
The `generateProxies` creates the Java classes we need for the service proxy, and 
the `compileJava` task generates the JavaScript we need for the browser and node.js. (I think.)

