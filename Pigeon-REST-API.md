# Pigeon REST API

>❗ Users can easily extend `Pigeon REST API` by adding new services using [Pigeon Input Plugins](https://github.com/INFINITE-TECHNOLOGY/PIGEON/wiki/Plugins#input-plugins).<br/>
This page describes only pre-defined standard `Pigeon REST API` resources.

- [Pigeon REST API](#pigeon-rest-api)
  * [enqueue](#enqueue)
  * [inputMessages](#inputmessages)
    + [findByInputQueueNameAndStatus](#findbyinputqueuenameandstatus)
    + [findByExternalIdAndSourceName](#findbyexternalidandsourcename)
    + [findByMessageStatusList](#findbymessagestatuslist)
  * [outputMessages](#outputmessages)
    + [findByMessageStatusList](#findbymessagestatuslist-1)
    + [searchByInputExternalIdAndSourceName](#searchbyinputexternalidandsourcename)
  * [httpLogs](#httplogs)
    + [findByExternalIdAndSourceName](#findbyexternalidandsourcename-1)
  * [readableHttpLogs](#readablehttplogs)
    + [findByInputMessageId](#findbyinputmessageid)

<small><i><a href='http://ecotrust-canada.github.io/markdown-toc/'>Table of contents generated with markdown-toc</a></i></small>


## enqueue

>❇ This is the primary use case for `Pigeon` - use it to enqueue a message for sending.

| Key | Value |
|---------------|---------|
| Purpose | Inserts (saves) a new [Input Message](https://github.com/INFINITE-TECHNOLOGY/PIGEON/wiki/Pigeon-Architecture#input-messages) entity - enqueues an original message for splitting and subsequent distribution to external URLs |
| URL Example | http://localhost:8089/pigeon/enqueue?sourceName=postman&inputQueueName=SELF_TEST_ECHO&externalId=11&anyBusinessField=ABCD |
| Allowed HTTP Methods | POST, GET |
| Request Content-types | Any |
| Response Content-types | JSON, YAML |
| Request Body format | Free-form text format (XML, JSON, YAML, text or any other) - to be interpreted/parsed (if needed) by the [Output Plugin](https://github.com/INFINITE-TECHNOLOGY/PIGEON/wiki/Plugins#output-plugins) and served as source of data to construct outgoing HTTP Message within the plugin.|
| sourceName | External system identifier, e.g. "QA Gateway". <br/>Used for duplicates check - `externalId` must be unique within same `sourceName`. |
| inputQueueName | Target [Input Queue](https://github.com/INFINITE-TECHNOLOGY/PIGEON/wiki/Pigeon.json#inputqueue-object) name to where the message is being enqueued. |
| externalId | ID of the message within external system. <br/>Used in duplicate checking - `externalId` should be unique within same `sourceName`. |
| format | Response format (YAML or JSON) |

## inputMessages

| Key | Value |
|---------------|---------|
| Purpose | [Input Messages](https://github.com/INFINITE-TECHNOLOGY/PIGEON/wiki/Pigeon-Architecture#input-messages) HATEOAS HAL Spring Data Rest Repository (allowing to create, delete, and view `Input Messages`) |
| URL examples |http://localhost:8089/pigeon/inputMessages{?page,size,sort}<br/>http://localhost:8089/pigeon/inputMessages/1<br/>http://localhost:8089/pigeon/inputMessages|
| Allowed HTTP Methods | GET,OPTIONS,HEAD,POST |
| Allowed Content-types | JSON |

### findByInputQueueNameAndStatus

| Key | Value |
|---------------|---------|
| Purpose | Useful to monitor specific [Input Queue](https://github.com/INFINITE-TECHNOLOGY/PIGEON/wiki/Pigeon.json#inputqueue-object) health. <br/> Find [Input Messages](https://github.com/INFINITE-TECHNOLOGY/PIGEON/wiki/Pigeon-Architecture#input-messages) by [Input Queue](https://github.com/INFINITE-TECHNOLOGY/PIGEON/wiki/Pigeon.json#inputqueue-object) name and [Input Message Statuses](https://github.com/INFINITE-TECHNOLOGY/PIGEON/blob/master/pigeon-lib/src/main/groovy/io/infinite/pigeon/other/MessageStatuses.groovy) |
| URL examples |http://localhost:8089/pigeon/inputMessages/search/findByInputQueueNameAndStatus{?inputQueueName,messageStatusList}<br/>http://localhost:8089/pigeon/inputMessages/search/findByInputQueueNameAndStatus?inputQueueName=SELF_TEST_FINANCIAL&messageStatusList=NEW,split,new|
| Allowed HTTP Methods | GET |
| Allowed Content-types | JSON |
| inputQueueName | [Input Queue](https://github.com/INFINITE-TECHNOLOGY/PIGEON/wiki/Pigeon.json#inputqueue-object) name as provided by external system during [enqueue](#enqueue). |
| messageStatusList | Comma-separated list of Input Message [Statuses](https://github.com/INFINITE-TECHNOLOGY/PIGEON/blob/master/pigeon-lib/src/main/groovy/io/infinite/pigeon/other/MessageStatuses.groovy) |

### findByExternalIdAndSourceName

| Key | Value |
|---------------|---------|
| Purpose | Useful to check individual [Input Messages](https://github.com/INFINITE-TECHNOLOGY/PIGEON/wiki/Pigeon-Architecture#input-messages) from a specific external `sourceName` with a known `externalId`. |
| URL examples |http://localhost:8089/pigeon/inputMessages/search/findByExternalIdAndSourceName{?externalId,sourceName}|
| Allowed HTTP Methods | GET |
| Allowed Content-types | JSON |
| externalId | `externalId` as provided by external system during [enqueue](#enqueue) of `Input Message`. |
| sourceName | `sourceName` as provided by external system during [enqueue](#enqueue) of `Input Message`. |


### findByMessageStatusList

| Key | Value |
|---------------|---------|
| Purpose | Useful to check if there are[Input Messages](https://github.com/INFINITE-TECHNOLOGY/PIGEON/wiki/Pigeon-Architecture#input-messages) in [statuses](https://github.com/INFINITE-TECHNOLOGY/PIGEON/blob/master/pigeon-lib/src/main/groovy/io/infinite/pigeon/other/MessageStatuses.groovy) (e.g. `new` or `split`).|
| URL examples |http://localhost:8089/pigeon/inputMessages/search/findByMessageStatusList{?messageStatusList}|
| Allowed HTTP Methods | GET |
| Allowed Content-types | JSON |
| messageStatusList | Comma-separated list of Input Message [Statuses](https://github.com/INFINITE-TECHNOLOGY/PIGEON/blob/master/pigeon-lib/src/main/groovy/io/infinite/pigeon/other/MessageStatuses.groovy) |

## outputMessages

| Key | Value |
|---------------|---------|
| Purpose | [Output Messages](https://github.com/INFINITE-TECHNOLOGY/PIGEON/wiki/Pigeon-Architecture#output-messages) HATEOAS HAL Spring Data Rest Repository (allowing to create, delete, and view `Output Messages`) |
| URL examples |http://localhost:8089/pigeon/outputMessages{?page,size,sort}<br/>http://localhost:8089/pigeon/outputMessages/1<br/>http://localhost:8089/pigeon/outputMessages|
| Allowed HTTP Methods | GET,OPTIONS,HEAD,POST |
| Allowed Content-types | JSON |

### findByMessageStatusList

| Key | Value |
|---------------|---------|
| Purpose | Useful to check if there are[Output Messages](https://github.com/INFINITE-TECHNOLOGY/PIGEON/wiki/Pigeon-Architecture#output-messages) in [statuses](https://github.com/INFINITE-TECHNOLOGY/PIGEON/blob/master/pigeon-lib/src/main/groovy/io/infinite/pigeon/other/MessageStatuses.groovy) (e.g. `error` or `no_connection`).|
| URL examples |http://localhost:8089/pigeon/outputMessages/search/findByMessageStatusList{?messageStatusList}|
| Allowed HTTP Methods | GET |
| Allowed Content-types | JSON |
| messageStatusList | Comma-separated list of Output Message [Statuses](https://github.com/INFINITE-TECHNOLOGY/PIGEON/blob/master/pigeon-lib/src/main/groovy/io/infinite/pigeon/other/MessageStatuses.groovy) |

### searchByInputExternalIdAndSourceName

| Key | Value |
|---------------|---------|
| Purpose | Useful to check what [Output Messages](https://github.com/INFINITE-TECHNOLOGY/PIGEON/wiki/Pigeon-Architecture#input-messages) have been produced after [splitting](https://github.com/INFINITE-TECHNOLOGY/PIGEON/wiki/Pigeon-Architecture#splitting) an `Input Message` from a specific external `sourceName` with a known `externalId`. |
| URL examples |http://localhost:8089/pigeon/outputMessages/search/searchByInputExternalIdAndSourceName{?externalId,sourceName}|
| Allowed HTTP Methods | GET |
| Allowed Content-types | JSON |
| externalId | `externalId` as provided by external system during [enqueue](#enqueue) of `Input Message`. |
| sourceName | `sourceName` as provided by external system during [enqueue](#enqueue) of `Input Message`. |

## httpLogs

>❇ Spring Data REST repositories support only JSON content-type, which results in escaping of special characters in the request and response body.
<br/>Therefore it is recommended to use specially designed [readableHttpLogs](#readablehttplogs) REST API which supports YAML format for raw message body output.

| Key | Value |
|---------------|---------|
| Purpose | [HTTP Logs](https://github.com/INFINITE-TECHNOLOGY/PIGEON/wiki/Pigeon-Architecture#http-logs) HATEOAS HAL Spring Data Rest Repository (allowing to create, delete, and view `HTTP Logs`) |
| URL examples |http://localhost:8089/pigeon/httpLogs{?page,size,sort}<br/>http://localhost:8089/pigeon/httpLogs/1<br/>http://localhost:8089/pigeon/httpLogs|
| Allowed HTTP Methods | GET,OPTIONS,HEAD,POST |
| Allowed Content-types | JSON |

### findByExternalIdAndSourceName

| Key | Value |
|---------------|---------|
| Purpose | Useful to review all [HTTP Logs](https://github.com/INFINITE-TECHNOLOGY/PIGEON/wiki/Pigeon-Architecture#http-logs) resulted in sending of `Output Message` to external URLs (filtering by initial `InputMessage` fields: `sourceName` and `externalId`. |
| URL examples |http://localhost:8089/pigeon/httpLogs/search/findByExternalIdAndSourceName{?externalId,sourceName}|
| Allowed HTTP Methods | GET |
| Allowed Content-types | JSON |
| externalId | `externalId` as provided by external system during [enqueue](#enqueue) of `Input Message`. |
| sourceName | `sourceName` as provided by external system during [enqueue](#enqueue) of `Input Message`. |

## readableHttpLogs

>❇ It is recommended to use YAML content-type with this API for improved readability.

| Key | Value |
|---------------|---------|
| Purpose | Displays human-readable (unescaped) [HTTP Logs](https://github.com/INFINITE-TECHNOLOGY/PIGEON/wiki/Pigeon-Architecture#http-logs). |
| URL Example | http://localhost:8089/pigeon/readableHttpLogs?format=yaml&sourceName=SELF_TEST_PLUGIN&externalId=1553093916225 |
| Allowed HTTP Methods | GET |
| Response Content-types | JSON, YAML |
| externalId | `externalId` as provided by external system during [enqueue](#enqueue) of `Input Message`. |
| sourceName | `sourceName` as provided by external system during [enqueue](#enqueue) of `Input Message`. |
| format | `YAML` or `JSON` |

### findByInputMessageId

| Key | Value |
|---------------|---------|
| Purpose | Useful to find logs for a one specific Input Message. |
| URL examples |http://localhost:8089/pigeon/readableHttpLogs/search/findByinputMessageId?inputMessageId=123&format=yaml|
| Allowed HTTP Methods | GET |
| Response Content-types | JSON, YAML|
| inputMessageId| `Input Message` Internal Unique ID (generated and provided by `Pigeon`) |
| format | `YAML` or `JSON` |