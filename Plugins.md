# Pigeon Plugins

This page is about `Pigeon Plugins` - user-defined programmatical extensions of `Pigeon`.

For general information about `Pigeon` application please refer to [Pigeon main wiki page](https://github.com/INFINITE-TECHNOLOGY/PIGEON/wiki).

> ❗ Refer to a collection of open source [Pigeon Plugins](https://github.com/INFINITE-TECHNOLOGY/PIGEON_PLUGINS) for quick pick-up on SDK.

## Introduction

`Pigeon` itself defines a mechanism of HTTP message distribution.

However it does not define neither incoming nor outgoing message formats.

This is left to the end-users - to implement their own propitiatory formats using a simple `Pigeon Plugin SDK` (Java/Groovy-based).

Furthermore - `Pigeon` behavior as a Web Application can also be extended using Plugins.

> ❇ You don't need IDE or any other special tools to develop or modify `Pigeon Plugins`. Even standard `notepad.exe` is enough. Once saved - the changes apply automatically - you don't even have to restart Pigeon.

## Pigeon Plugins SDK

Each `Pigeon Plugin` is nothing more than just a file with `.groovy` extension, containing a `Groovy` script or a `Java` code (interpreted by Groovy compiler).

By the SDK we mean a number of dependencies (JAR libraries) available to be used in Plugin code, as well as Plugin Parameter Binding - the "arguments" passed to the Plugin each time `Pigeon` runs it.

The binding is specific to individual `Plugin Types` and details can be found in the below sections.

The available JARs include:

```

antlr:antlr:2.7.7
com.amazonaws:aws-java-sdk-core:1.11.449
com.amazonaws:aws-java-sdk-kms:1.11.449
com.amazonaws:aws-java-sdk-s3:1.11.449
com.amazonaws:jmespath-java:1.11.449
com.beust:jcommander:1.72
com.fasterxml.jackson.core:jackson-annotations:2.9.0
com.fasterxml.jackson.core:jackson-core:2.9.7
com.fasterxml.jackson.core:jackson-databind:2.9.7
com.fasterxml.jackson.dataformat:jackson-dataformat-cbor:2.6.7
com.fasterxml.jackson.dataformat:jackson-dataformat-yaml:2.9.7
com.fasterxml.jackson.datatype:jackson-datatype-jdk8:2.9.7
com.fasterxml.jackson.datatype:jackson-datatype-jsr310:2.9.7
com.fasterxml.jackson.module:jackson-module-parameter-names:2.9.7
com.fasterxml:classmate:1.3.4
com.h2database:h2:1.4.197
com.neovisionaries:nv-i18n:1.23
com.thoughtworks.qdox:qdox:1.12.1
com.zaxxer:HikariCP:3.2.0
commons-cli:commons-cli:1.4
commons-codec:commons-codec:1.10
commons-logging:commons-logging:1.2
info.picocli:picocli:3.7.0
io.infinite:blackbox:1.0.18
io.infinite:bobbin:2.0.4
io.infinite:carburetor:3.0.4
io.infinite:pigeon-lib:1.0.0-RC3
io.infinite:supplies:1.1.4
io.micrometer:micrometer-core:1.1.1
javax.activation:javax.activation-api:1.2.0
javax.annotation:javax.annotation-api:1.3.2
javax.persistence:javax.persistence-api:2.2
javax.transaction:javax.transaction-api:1.3
javax.validation:validation-api:2.0.1.Final
javax.xml.bind:jaxb-api:2.3.1
jline:jline:2.14.6
joda-time:joda-time:2.8.1
net.bytebuddy:byte-buddy:1.8.17
org.apache.ant:ant:1.9.13
org.apache.ant:ant-antlr:1.9.13
org.apache.ant:ant-junit:1.9.13
org.apache.ant:ant-launcher:1.9.13
org.apache.httpcomponents:httpclient:4.5.5
org.apache.httpcomponents:httpcore:4.4.9
org.apache.logging.log4j:log4j-api:2.11.1
org.apache.logging.log4j:log4j-to-slf4j:2.11.1
org.apache.tomcat.embed:tomcat-embed-core:9.0.13
org.apache.tomcat.embed:tomcat-embed-el:9.0.13
org.apache.tomcat.embed:tomcat-embed-websocket:9.0.13
org.apache.tomcat:tomcat-annotations-api:9.0.13
org.apiguardian:apiguardian-api:1.0.0
org.aspectj:aspectjweaver:1.9.2
org.atteo:evo-inflector:1.2.2
org.codehaus.groovy:groovy:2.5.4
org.codehaus.groovy:groovy-ant:2.5.4
org.codehaus.groovy:groovy-cli-commons:2.5.4
org.codehaus.groovy:groovy-cli-picocli:2.5.4
org.codehaus.groovy:groovy-console:2.5.4
org.codehaus.groovy:groovy-datetime:2.5.4
org.codehaus.groovy:groovy-docgenerator:2.5.4
org.codehaus.groovy:groovy-groovydoc:2.5.4
org.codehaus.groovy:groovy-groovysh:2.5.4
org.codehaus.groovy:groovy-jmx:2.5.4
org.codehaus.groovy:groovy-json:2.5.4
org.codehaus.groovy:groovy-jsr223:2.5.4
org.codehaus.groovy:groovy-macro:2.5.4
org.codehaus.groovy:groovy-nio:2.5.4
org.codehaus.groovy:groovy-servlet:2.5.4
org.codehaus.groovy:groovy-sql:2.5.4
org.codehaus.groovy:groovy-swing:2.5.4
org.codehaus.groovy:groovy-templates:2.5.4
org.codehaus.groovy:groovy-xml:2.5.4
org.dom4j:dom4j:2.1.1
org.hamcrest:hamcrest-core:1.3
org.hdrhistogram:HdrHistogram:2.1.9
org.hibernate.common:hibernate-commons-annotations:5.0.4.Final
org.hibernate.validator:hibernate-validator:6.0.13.Final
org.hibernate:hibernate-core:5.3.7.Final
org.javassist:javassist:3.23.1-GA
org.jboss.logging:jboss-logging:3.3.2.Final
org.jboss:jandex:2.0.5.Final
org.latencyutils:LatencyUtils:2.0.3
org.slf4j:jul-to-slf4j:1.7.25
org.slf4j:slf4j-api:1.7.25
org.springframework.boot:spring-boot:2.1.1.RELEASE
org.springframework.boot:spring-boot-actuator:2.1.1.RELEASE
org.springframework.boot:spring-boot-actuator-autoconfigure:2.1.1.RELEASE
org.springframework.boot:spring-boot-autoconfigure:2.1.1.RELEASE
org.springframework.boot:spring-boot-starter:2.1.1.RELEASE
org.springframework.boot:spring-boot-starter-actuator:2.1.1.RELEASE
org.springframework.boot:spring-boot-starter-aop:2.1.1.RELEASE
org.springframework.boot:spring-boot-starter-data-jpa:2.1.1.RELEASE
org.springframework.boot:spring-boot-starter-data-rest:2.1.1.RELEASE
org.springframework.boot:spring-boot-starter-jdbc:2.1.1.RELEASE
org.springframework.boot:spring-boot-starter-json:2.1.1.RELEASE
org.springframework.boot:spring-boot-starter-logging:2.1.1.RELEASE
org.springframework.boot:spring-boot-starter-tomcat:2.1.1.RELEASE
org.springframework.boot:spring-boot-starter-web:2.1.1.RELEASE
org.springframework.data:spring-data-commons:2.1.3.RELEASE
org.springframework.data:spring-data-jpa:2.1.3.RELEASE
org.springframework.data:spring-data-rest-core:3.1.3.RELEASE
org.springframework.data:spring-data-rest-webmvc:3.1.3.RELEASE
org.springframework.hateoas:spring-hateoas:0.25.0.RELEASE
org.springframework.plugin:spring-plugin-core:1.2.0.RELEASE
org.springframework:spring-aop:5.1.3.RELEASE
org.springframework:spring-aspects:5.1.3.RELEASE
org.springframework:spring-beans:5.1.3.RELEASE
org.springframework:spring-context:5.1.3.RELEASE
org.springframework:spring-core:5.1.3.RELEASE
org.springframework:spring-expression:5.1.3.RELEASE
org.springframework:spring-jcl:5.1.3.RELEASE
org.springframework:spring-jdbc:5.1.3.RELEASE
org.springframework:spring-orm:5.1.3.RELEASE
org.springframework:spring-tx:5.1.3.RELEASE
org.springframework:spring-web:5.1.3.RELEASE
org.springframework:spring-webmvc:5.1.3.RELEASE
org.yaml:snakeyaml:1.23
software.amazon.ion:ion-java:1.0.2
```

Additionally JARs deployed by the user in the `lib` directory are also available on the Classpath (e.g. MySQLConnector).

## Plugin Types

There are 2 types of `Pigeon Plugins` supported:
* Input Plugins
* Output Plugins

`Pigeon Plugins` are placed on a file system according to the [Pigeon Paths Configuration](https://github.com/INFINITE-TECHNOLOGY/PIGEON/wiki#plugins).

### Input Plugins

`Input Plugins` are used to extend the `Pigeon` functionality as of a Web Application.

The typical examples of such expansion are:
* Self Test plugins
* Mock Service plugins

Each input plugin becomes available as a `resource` (with a same name as Plugin except for the file extension) on the `Pigeon` URL context path.

### Input Plugin Types

There are 2 types of `Input Plugins` supported:
* Input HTTP Plugins
* Input REST Plugins

`Input Plugins` placed in the `Input Plugins` path become available as the resource on `Pigeon` URL Input plugins context path, as configured in [application.properties](https://github.com/INFINITE-TECHNOLOGY/PIGEON/wiki#web-application-settings):
```
<http(s)>://<pigeon ip>:<pigeon port>/<pigeon context path>/plugins/input/<input plugin type>/<plugin name>
```

#### Input HTTP Plugins

Plugins placed in the `Input HTTP Plugins` path become available as the resource on `Pigeon` URL HTTP plugins context path, as configured in [application.properties](https://github.com/INFINITE-TECHNOLOGY/PIGEON/wiki#web-application-settings):
```
<http(s)>://<pigeon ip>:<pigeon port>/<pigeon context path>/plugins/input/rest/<plugin name>
```

For example:
http://localhost:8089/pigeon/plugins/input/http/MOCK_SMSGLOBAL_HTTP

The `resource` name in the end of URL corresponds to `Plugin Name` - and to its file name on the disk (however file name has `.groovy` extension which is removed from the `resource` name.

#### Input REST Plugins

### Output Plugins

## Changing and adding Plugins

Restart