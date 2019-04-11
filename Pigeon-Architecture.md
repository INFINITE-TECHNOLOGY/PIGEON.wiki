# Pigeon Architecture

>❗ This page describes technical details of Pigeon.<br/>
Please refer to [Pigeon.json](https://github.com/INFINITE-TECHNOLOGY/PIGEON/wiki/Pigeon.json) Wiki page for details on how to configure Pigeon.

## Infrastructure Architecture Diagram

![GeneralArchitecture.png](https://i-t.io/Pigeon/documentation/images/GeneralArchitecture.png)

## Pigeon Architecture Diagram

[Enlarge Image](https://i-t.io/Pigeon/documentation/images/PigeonArchitecture.png)

![PigeonArchitecture.png](https://i-t.io/Pigeon/documentation/images/PigeonArchitecture.png)

## Entities

### Input Messages

Enqueued initial raw external messages.

| Field | Description |
|---------------|---------|
| id | Auto-generated internal ID |
| externalId | External ID explicitly provided by external system during [enqueue](https://github.com/INFINITE-TECHNOLOGY/PIGEON/wiki/Pigeon-REST-API#enqueue). |
| sourceName | External system identifier, e.g. "QA Gateway". |
| payload | Free-form text format (XML, JSON, YAML, text or any other) - to be interpreted/parsed (if needed) by the [Output Plugin](https://github.com/INFINITE-TECHNOLOGY/PIGEON/wiki/Plugins#output-plugins) and served as source of data to construct outgoing HTTP Message within the plugin. |
| inputQueueName | Target [Input Queue](https://github.com/INFINITE-TECHNOLOGY/PIGEON/wiki/Pigeon.json#inputqueue-object) name to where the message is being enqueued. |
| status | [Input Message Status](https://github.com/INFINITE-TECHNOLOGY/PIGEON/blob/master/pigeon-lib/src/main/groovy/io/infinite/pigeon/other/MessageStatuses.groovy):<br/>`new` - Ready to be polled by corresponding [Input Thread](#input-threads)<br/>`split` - final status of `Input Message` - processed by corresponding [Input Thread](#input-threads).</br>|
| insertTime | Auto-generated date when message has been [enqueued](https://github.com/INFINITE-TECHNOLOGY/PIGEON/wiki/Pigeon-REST-API#enqueue) |
| outputMessages | Array of [Output Messages](#output-messages) inserted by [Input Thread](#input-threads) during [splitting](#splitting) |

#### Input Message Statuses

### Output Messages

#### Output Message Statuses

### HTTP Logs

## Threads

### Input Threads

`Input Thread` scans this table (as per `pollPeriodMilliseconds` parameter of the [Input Queue Configuration](https://github.com/INFINITE-TECHNOLOGY/PIGEON/wiki/Pigeon.json#inputqueue-object) in [Pigeon.json](https://github.com/INFINITE-TECHNOLOGY/PIGEON/wiki/Pigeon.json)):
* messages in `new` and `NEW` [Input Message Statuses](https://github.com/INFINITE-TECHNOLOGY/PIGEON/blob/master/pigeon-lib/src/main/groovy/io/infinite/pigeon/other/MessageStatuses.groovy).

### Output Threads

### Sender Threads

#### Sender Classes

## Concepts

### Bulk Upload

### Retries

### Duplicates prevention

### Splitting