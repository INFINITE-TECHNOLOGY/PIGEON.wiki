# Pigeon Plugins

This page is about `Pigeon Plugins` - user-defined programmatical extensions of `Pigeon`.

For general information about `Pigeon` application please refer to [Pigeon main wiki page](https://github.com/INFINITE-TECHNOLOGY/PIGEON/wiki).

> ❗ Refer to a collection of open source [Pigeon Plugins](https://github.com/INFINITE-TECHNOLOGY/PIGEON_PLUGINS) for quick pick-up on SDK.

## Contents

- [Pigeon Plugins](#pigeon-plugins)
  * [Contents](#contents)
  * [Introduction](#introduction)
  * [Pigeon Plugins SDK](#pigeon-plugins-sdk)
    + [Available modules](#available-modules)
    + [Runtime data (variables) plugin binding](#runtime-data--variables--plugin-binding)
    + [Logging](#logging)
  * [Plugin Types](#plugin-types)
    + [Input Plugins](#input-plugins)
      - [Input HTTP Plugins](#input-http-plugins)
        * [Input HTTP Plugins Variables Binding](#input-http-plugins-variables-binding)
      - [Input REST Plugins](#input-rest-plugins)
        * [Input REST Plugins Variables Binding](#input-rest-plugins-variables-binding)
    + [Output Plugins](#output-plugins)
        * [Output Plugins Variables Binding](#output-plugins-variables-binding)
  * [Changing and adding Plugins](#changing-and-adding-plugins)

<small><i><a href='http://ecotrust-canada.github.io/markdown-toc/'>Table of contents generated with markdown-toc</a></i></small>


## Introduction

`Pigeon` itself defines a mechanism of HTTP message distribution.

However it does not define neither incoming nor outgoing message formats.

This is left to the end-users - to implement their own propitiatory formats using a simple `Pigeon Plugin SDK` (Java/Groovy-based).

Furthermore - `Pigeon` behavior as a Web Application can also be extended using Plugins.

> ❇ You don't need IDE or any other special tools to develop or modify `Pigeon Plugins`. Even standard `notepad.exe` is enough. Once saved - the changes apply automatically - you don't even have to restart Pigeon.<br/>
The goal is to enable rapid development and deployment of the changes - if you want you can change Plugin code directly on Production system - and the changes will reflect immediately.<br/>_There are such situations... The `Pigeon` takes it with an understanding._

## Pigeon Plugins SDK

Each `Pigeon Plugin` is nothing more than just a file with `.groovy` extension, containing a `Groovy` script or a `Java` code (compiled by Groovy Compiler).

By the `SDK` we mean a number of JAR modules already available to be used in Plugin code, as well as Plugin Variables Binding - the input data "variables" passed to the Plugin each time `Pigeon` runs it.

### Available modules

Please refer to `Pigeon` Gradle Build Scan for convenient view on the list of available classpath modules (JARs):

> ❇ [Pigeon Build Scan dependency list](https://scans.gradle.com/s/x327lddp5um4w/dependencies?toggled=W1swXSxbMCwxXSxbMCwxLFswXV0sWzAsMSxbMCw3M11dLFswLDEsWzAsNzMsNzRdXSxbMCwxLFswLDczLDc0LDk4XV1d)

In short by default the following modules are available to be used in 'Pigeon Plugins' code:
* Groovy
* Spring Boot
* Jackson Databind (JSON and YAML - via SnakeYaml)
* [BlackBox](https://github.com/INFINITE-TECHNOLOGY/BLACKBOX) - logging code automation
* [Bobbin](https://github.com/INFINITE-TECHNOLOGY/BOBBIN) - SLF4J logger

Additionally JARs deployed by the user in the `lib` directory are also available on the Classpath (e.g. MySQLConnector or any other user-selected JARs).

### Runtime data (variables) plugin binding

`Pigeon` passes several objects serving as variables to the `plugin` upon its execution.

Generally the binding objects are accessed as follows from within the `plugin` code:

```groovy
Object pluginArgument = binding.getVariable("pluginArgumentName")
```

> ❇ `binding` is pre-defined Groovy script global variable.

The available data binding variables are specific to individual `Plugin Types` and details can be found in the below sections.

### Logging

The `Pigeon` takes amazing care about logging - including the User-defined `Pigeon Plugins`!<br/>
In practice the users writing or modifying `Pigeon Plugins` do not have to write any logging code - they just need to annotate their classes or methods with [@BlackBox](https://github.com/INFINITE-TECHNOLOGY/BLACKBOX) annotation - and the logging code will be added automatically using the [Carburetor configuration](https://github.com/INFINITE-TECHNOLOGY/PIGEON/wiki#carburetorjson).<br/>That's it - the logs will start to output according to [Bobbin configuration](https://github.com/INFINITE-TECHNOLOGY/PIGEON/wiki#bobbinjson).

## Plugin Types

`Pigeon Plugins` are placed on a file system according to the [Pigeon Paths Configuration](https://github.com/INFINITE-TECHNOLOGY/PIGEON/wiki#pigeon-configuration-paths) in [application.properties](https://github.com/INFINITE-TECHNOLOGY/PIGEON/wiki#applicationproperties):

```
pigeonOutPluginsDir=./conf/plugins/output/
pigeonInputPluginsRestDir=./conf/plugins/input/rest/
pigeonInputPluginsHttpDir=./conf/plugins/input/http/
```

The relative directory structure of Plugins normally is the following:

* `{Pigeon Home}`
  * `plugins`
    * `input`
      * `http`
      * `rest`
    * `output`

### Input Plugins

`Input Plugins` are used to extend the `Pigeon` functionality as a _Web Application_, i.e. acting as a _Server_.

As the primary use case of `Pigeon` is acting as a _Client_ connecting to external endpoints - it is a safe assumption to say that `Input Plugins` server mainly the the supplementary internal role, not being critical for the `Pigeon` mission on Production.

The typical examples of such expansion are:
* Self Test plugins
* Mock Service plugins

Each input plugin becomes available as a URL `resource` (with a same name as Plugin except for the file extension) on the `Pigeon` URL context path:

```
<http(s)>://<pigeon ip>:<pigeon port>/<pigeon context path>/plugins/input/<input plugin type>/<plugin name excluding file extension>
```

The `resource` name in the end of URL corresponds to `Plugin Name` - and to its file name on the disk (however file name has `.groovy` extension which is removed from the `resource` name.

> ❗ Currently only `POST` and `GET` HTTP Methods are supported in all types of `Input Plugins`.

#### Input HTTP Plugins

`Input HTTP Plugins` are a generic form of `Input Plugin` and allow full manual control within the plugin over both HTTP Request and Response, including content type and response body.

However `Input HTTP Plugins` lack automatic content type negotiation feature of [Input REST Plugins](#input-rest-plugins).

Use `Input HTTP Plugins` when you are exactly know the supported content types that are going to be used as well the expected response body format, for example SMS Gateway "HTTP API" mocking or forwarding:
* [FORWARD_SMSGLOBAL_HTTP.groovy](https://github.com/INFINITE-TECHNOLOGY/PIGEON_PLUGINS/blob/master/src/conf/plugins/input/http/FORWARD_SMSGLOBAL_HTTP.groovy)
* [MOCK_SMSGLOBAL_HTTP.groovy](https://github.com/INFINITE-TECHNOLOGY/PIGEON_PLUGINS/blob/master/src/conf/plugins/input/http/MOCK_SMSGLOBAL_HTTP.groovy)

`Input HTTP Plugins` become available as URL resources on the below path:

```
<http(s)>://<pigeon ip>:<pigeon port>/<pigeon context path>/plugins/input/http/<plugin name excluding file extension>
```

For example:
http://localhost:8089/pigeon/plugins/input/http/MOCK_SMSGLOBAL_HTTP

##### Input HTTP Plugins Variables Binding

| Variable name | Class   | Description |
|---------------|---------|-------------|
| httpServletRequest | [HttpServletRequest](https://tomcat.apache.org/tomcat-5.5-doc/servletapi/javax/servlet/http/HttpServletRequest.html) | Actual HttpServletRequest with the HTTP Request data such as Headers, URL |
| httpServletResponse | [HttpServletResponse](https://tomcat.apache.org/tomcat-5.5-doc/servletapi/javax/servlet/http/HttpServletResponse.html) | A modifiable response that will be returned to the Client calling this `Input Plugin`.<br/>You can modify HTTP Response Headers and Body using this variable. |
| inputMessageRepository | [InputMessageRepository](https://github.com/INFINITE-TECHNOLOGY/PIGEON/blob/master/pigeon-lib/src/main/groovy/io/infinite/pigeon/springdatarest/repositories/InputMessageRepository.groovy) | Using this variable you can save and query `Pigeon` [Input Messages](https://github.com/INFINITE-TECHNOLOGY/PIGEON/wiki/Pigeon-Architecture#input-messages) |
| requestBody | String | Use this variable to reliably access the complete HTTP Request Body as a String.<br/>Note: `""` - empty String for `GET` HTTP Requests. |

> ❇ Input HTTP Plugin must return a String containing raw Response Body.

#### Input REST Plugins

`Input REST Plugins` are a more specific form of `Input Plugin` and act upon an existing REST support within `Pigeon` (Spring REST Controller).

This allows such features as automatic `content type negotiation` and Response Body serialization.

However the control over the Response is more limited (comparing to `Input HTTP Plugins`): the response must object correspond to [CustomResponse](https://github.com/INFINITE-TECHNOLOGY/PIGEON/blob/master/pigeon-lib/src/main/groovy/io/infinite/pigeon/springdatarest/controllers/CustomResponse.groovy) class (which is just an enclosure of any other custom response Object without class constraints).

Furthermore - the `HttpServletResponse` is not available in the `Input REST Plugin` variable binding.

Use `Input REST Plugins` when there are no explicit requirements for Response Body format and you want to benefit from the above REST API features, e.g. mocking external `Pigeon` endpoints for automatic self testing and validations:
* [EchoTest.groovy](https://github.com/INFINITE-TECHNOLOGY/PIGEON_PLUGINS/blob/master/src/conf/plugins/input/rest/EchoTest.groovy)
* [SelfTest.groovy](https://github.com/INFINITE-TECHNOLOGY/PIGEON_PLUGINS/blob/master/src/conf/plugins/input/rest/SelfTest.groovy)
* [MockTimeout.groovy](https://github.com/INFINITE-TECHNOLOGY/PIGEON_PLUGINS/blob/master/src/conf/plugins/input/rest/MockTimeout.groovy)

`Input REST Plugins` become available as URL resources on the below path:

```
<http(s)>://<pigeon ip>:<pigeon port>/<pigeon context path>/plugins/input/rest/<plugin name excluding file extension>
```

For example:
http://localhost:8089/pigeon/plugins/input/rest/SelfTest

To specify desired response content type, pass the `format` URL Query String parameter with the supported value:
* json
* yaml

> ❇ [CustomResponse](https://github.com/INFINITE-TECHNOLOGY/PIGEON/blob/master/pigeon-lib/src/main/groovy/io/infinite/pigeon/springdatarest/controllers/CustomResponse.groovy) is automatically serialized using specified format, you don't have to worry about that in the REST Plugin code.

For example:
http://localhost:8089/pigeon/plugins/input/rest/SelfTest?format=yaml

> ❇ Default format is `json`.

##### Input REST Plugins Variables Binding

| Variable name | Class   | Description |
|---------------|---------|-------------|
| httpServletRequest | [HttpServletRequest](https://tomcat.apache.org/tomcat-5.5-doc/servletapi/javax/servlet/http/HttpServletRequest.html) | Actual HttpServletRequest with the HTTP Request data such as Headers, URL |
| inputMessageRepository | [InputMessageRepository](https://github.com/INFINITE-TECHNOLOGY/PIGEON/blob/master/pigeon-lib/src/main/groovy/io/infinite/pigeon/springdatarest/repositories/InputMessageRepository.groovy) | Using this variable you can save and query `Pigeon` [Input Messages](https://github.com/INFINITE-TECHNOLOGY/PIGEON/wiki/Pigeon-Architecture#input-messages) |
| requestBody | String | Use this variable to reliably access the complete HTTP Request Body as a String. |

> ❇ Input REST Plugin must return a `ResponseEntity<CustomResponse>` (ref. [ResponseEntity](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/http/ResponseEntity.html) and [CustomResponse](https://github.com/INFINITE-TECHNOLOGY/PIGEON/blob/master/pigeon-lib/src/main/groovy/io/infinite/pigeon/springdatarest/controllers/CustomResponse.groovy)).

### Output Plugins

`Output Plugins` are the primary functionality of `Pigeon`.

They are used to create the actual HTTP Message that is being sent to external endpoints (URLs).

In `Output Plugins` you have control over:
* URL
* HTTP Method
* Request Headers
* Request Body

Each external URL ([Output Queue](https://github.com/INFINITE-TECHNOLOGY/PIGEON/wiki/Pigeon.json#outputqueue-object)) is assigned an `Output Plugin`, which will be called to create the HTTP Request:

```json
{
  "name": "SELF_TEST_ECHO_HTTP",
  "url": "http://localhost:8089/pigeon/plugins/input/rest/EchoTest?format=yaml",
  "conversionModuleName": "PASSTHROUGH_POST.groovy",
  "senderClassName": "io.infinite.pigeon.http.SenderDefaultHttp"
}
```

This allows to send one [Input Message](https://github.com/INFINITE-TECHNOLOGY/PIGEON/wiki/Pigeon-Architecture#input-messages) to multiple URLs in different output formats.

The `conversionModuleName` variable contains the `Output Plugin` name including the file extension.

> ❗ It is `Output Plugins` the place where you will define the propriatory outgoing HTTP Message formats, which is specific to your business functionality or API.

Refer to basic examples of `Output Plugins`:
* [PASSTHROUGH_GET.groovy](https://github.com/INFINITE-TECHNOLOGY/PIGEON_PLUGINS/blob/master/src/conf/plugins/output/PASSTHROUGH_GET.groovy)
* [PASSTHROUGH_POST.groovy](https://github.com/INFINITE-TECHNOLOGY/PIGEON_PLUGINS/blob/master/src/conf/plugins/output/PASSTHROUGH_POST.groovy)

##### Output Plugins Variables Binding

| Variable name | Class   | Description |
|---------------|---------|-------------|
| httpRequest | [HttpRequest](https://github.com/INFINITE-TECHNOLOGY/PIGEON/blob/master/pigeon-lib/src/main/groovy/io/infinite/pigeon/http/HttpRequest.groovy) | This is the primary variable using which you can construct actual outgoing HTTP Request that will be sent to external endpoint, including the HTTP Request data such as Headers, URL and Request Body |
| outputQueue | [OutputQueue](https://github.com/INFINITE-TECHNOLOGY/PIGEON/blob/master/pigeon-lib/src/main/groovy/io/infinite/pigeon/conf/OutputQueue.groovy) | The [Output Queue](https://github.com/INFINITE-TECHNOLOGY/PIGEON/wiki/Pigeon.json#outputqueue-object) configuration object, which contains the configuration to where the message should be sent and how (URL, extensions, httpProperties). Recommended to be used as read-only variable.|
| inputMessage | [InputMessage](https://github.com/INFINITE-TECHNOLOGY/PIGEON/blob/master/pigeon-lib/src/main/groovy/io/infinite/pigeon/springdatarest/entities/InputMessage.groovy) | The original source [Input Message](https://github.com/INFINITE-TECHNOLOGY/PIGEON/wiki/Pigeon-Architecture#input-messages) that triggerred sending process and applying this `Output Plugin`. Recommended to be used as read-only variable.|
| outputMessage | [OutputMessage](https://github.com/INFINITE-TECHNOLOGY/PIGEON/blob/master/pigeon-lib/src/main/groovy/io/infinite/pigeon/springdatarest/entities/OutputMessage.groovy) | This variable contains [Output Message](https://github.com/INFINITE-TECHNOLOGY/PIGEON/wiki/Pigeon-Architecture#output-messages) data such as `attemptsCount` which can affect the body of `httpRequest`. Recommended to be used as read-only variable.|

> ❇ `Output Plugins` are void; they do not return any object. Rather than that, they alter the input `httpRequest` variable.

## Changing and adding Plugins

If you copy or change the Plugin files, the changes (or new plugins) will automatically reflect in the Pigeon configuration.

No restart is required.

However if you change `Pigeon.json` - it is needed to restart Pigeon.