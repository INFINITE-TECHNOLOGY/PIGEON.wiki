# Pigeon REST API

>❗ Users can easily extend `Pigeon REST API` using [Pigeon Input Plugins](https://github.com/INFINITE-TECHNOLOGY/PIGEON/wiki/Plugins#input-plugins).<br/>
This page describes only pre-defined standard `Pigeon REST API` resources.

## `enqueue`

| Key | Value |
|---------------|---------|
| Purpose | Inserts (saves) a new [Input Message](https://github.com/INFINITE-TECHNOLOGY/PIGEON/wiki/Pigeon-Architecture#input-messages) entity - enqueues an original message for splitting and subsequent distribution to external URLs |
| URL Example | http://localhost:8089/pigeon/enqueue?source=postman&endpoint=SELF_TEST_ECHO&txn_id=11 |
| Allowed HTTP Methods | POST |
| Allowed Content-types | JSON, YAML |
| Request Body format | Free-form text format (XML, JSON, YAML, text or any other) - to be interpreted/parsed (if needed) by the [Output Plugin](https://github.com/INFINITE-TECHNOLOGY/PIGEON/wiki/Plugins#output-plugins) and served as source of data to construct outgoing HTTP Message within the plugin.|


## `inputMessages`

| Key | Value |
|---------------|---------|
| Purpose | [Input Messages](https://github.com/INFINITE-TECHNOLOGY/PIGEON/wiki/Pigeon-Architecture#input-messages) HATEOAS HAL Spring Data Rest Repository |
| URL examples |http://localhost:8089/pigeon/inputMessages{?page,size,sort}<br/>http://localhost:8089/pigeon/inputMessages/1<br/>http://localhost:8089/pigeon/inputMessages|
| Allowed HTTP Methods | GET,OPTIONS,HEAD,POST |
| Allowed Content-types | JSON |

### `findByInputQueueNameAndStatus`

| Key | Value |
|---------------|---------|
| Purpose | Find [Input Messages](https://github.com/INFINITE-TECHNOLOGY/PIGEON/wiki/Pigeon-Architecture#input-messages) by [Input Queue](https://github.com/INFINITE-TECHNOLOGY/PIGEON/wiki/Pigeon.json#inputqueue-object) name and [Input Message Status List](https://github.com/INFINITE-TECHNOLOGY/PIGEON/blob/master/pigeon-lib/src/main/groovy/io/infinite/pigeon/other/MessageStatusSets.groovy) |
| URL examples |http://localhost:8089/pigeon/inputMessages/search/findByInputQueueNameAndStatus{?inputQueueName,messageStatusList}<br/>http://localhost:8089/pigeon/inputMessages/search/findByInputQueueNameAndStatus?inputQueueName=SELF_TEST_FINANCIAL&messageStatusList=NEW,split,new|
| Allowed HTTP Methods | GET |
| Allowed Content-types | JSON |

### `findByExternalIdAndSourceName`

### `findDuplicates`

### `findByMessageStatusList`

## `outputMessages`

### `getMaxId`

### `masterQueryRetry`

### `findByMessageStatusList`

### `searchByInputExternalIdAndSourceName`

## `httpLogs`

### `findByExternalIdAndSourceName`

## `readableHttpLogs`