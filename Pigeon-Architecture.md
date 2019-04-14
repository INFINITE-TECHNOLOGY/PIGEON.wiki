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

`Input Message` entity  reflects external messages enqueued into [Input Queue](https://github.com/INFINITE-TECHNOLOGY/PIGEON/wiki/Pigeon.json#inputqueue-object).

It holds raw data such as initial message text.

The underlying DB table reflects the [Input Queue](https://github.com/INFINITE-TECHNOLOGY/PIGEON/wiki/Pigeon.json#inputqueue-object) itself (combined by names).

| Field | Description |
|---------------|---------|
| id | Auto-generated internal ID |
| externalId | External ID explicitly provided by external system during [enqueue](https://github.com/INFINITE-TECHNOLOGY/PIGEON/wiki/Pigeon-REST-API#enqueue). |
| sourceName | External system identifier, e.g. "QA Gateway". |
| payload | Free-form text format (XML, JSON, YAML, text or any other) - to be interpreted/parsed (if needed) by the [Output Plugin](https://github.com/INFINITE-TECHNOLOGY/PIGEON/wiki/Plugins#output-plugins) and served as source of data to construct outgoing HTTP Message within the plugin. |
| inputQueueName | Target [Input Queue](https://github.com/INFINITE-TECHNOLOGY/PIGEON/wiki/Pigeon.json#inputqueue-object) name to where the message is being enqueued.<br/> This identifies the distribution group of the message. |
| status | [Input Message Status](https://github.com/INFINITE-TECHNOLOGY/PIGEON/blob/master/pigeon-lib/src/main/groovy/io/infinite/pigeon/other/MessageStatuses.groovy):<br/>`new`<br/>`split`|
| insertTime | Auto-generated date when message has been [enqueued](https://github.com/INFINITE-TECHNOLOGY/PIGEON/wiki/Pigeon-REST-API#enqueue) |
| outputMessages | Array of [Output Messages](#output-messages) inserted by [Input Thread](#input-threads) during [splitting](#splitting) |

#### Input Message Statuses

* `renewed` - indicates that `Pigeon` has identified this message to be outside of configured processing time model (e.g. it was in status `new` during startup of `Pigeon`) - and therefore it should be handled by [Retry Mechanism](#retries) directly.
Please see more details on `renewed` `Input Message` status in the [Main Thread](#main-thread) section.
* `new` - initial enqueued status - ready to be polled by corresponding [Input Thread](#input-threads)
* `duplicate` - indicates that [Duplicates Prevention](#duplicates-prevention) check has failed for this message
* `split` - final status of `Input Message` - processed by corresponding [Input Thread](#input-threads)

#### Input Message Status Transition Graph

![InputMessageStatusTransitionGraph.png](https://i-t.io/Pigeon/documentation/images/InputMessageStatusTransitionGraph.png)

### Output Messages

`Output Message` entity  reflects [Input Messages](#input-messages) [split](#splitting) into multiple [Output Queues](https://github.com/INFINITE-TECHNOLOGY/PIGEON/wiki/Pigeon.json#outputqueue-object) to be prepared for sending.

It holds [Output Queue](https://github.com/INFINITE-TECHNOLOGY/PIGEON/wiki/Pigeon.json#outputqueue-object)-specific data, such as configured URL and attempts count.

>❗ One `Output Message` can have multiple sending attempts reflected as [HTTP Logs](#http-logs) - just the attempt counter is increased; no new records are inserted into `Output Messages` table for subsequent attempts.

The underlying DB table reflects the [Output Queues](https://github.com/INFINITE-TECHNOLOGY/PIGEON/wiki/Pigeon.json#outputqueue-object) itself (combined by names).

| Field | Description |
|---------------|---------|
| id | Auto-generated internal ID |
| inputMessage | A link to the initial originating [Input Message](#input-messages) |
| outputQueueName | Target [Output Queue](https://github.com/INFINITE-TECHNOLOGY/PIGEON/wiki/Pigeon.json#outputqueue-object) name to where the message is being enqueued.<br/> This identifies the sending process and details to specific recipient. |
| url | URL as per configuration of [Output Queue](https://github.com/INFINITE-TECHNOLOGY/PIGEON/wiki/Pigeon.json#outputqueue-object). <br/>[Output Plugins](https://github.com/INFINITE-TECHNOLOGY/PIGEON/wiki/Plugins#output-plugins) can override this value. |
| attemptsCount | How many attempts (both successful and unsuccessful) has been done to send this message. |
| status | [Output Message Status](#output-message-statuses) |
| outputThreadName | Name of the output thread (contains [Output Queue](https://github.com/INFINITE-TECHNOLOGY/PIGEON/wiki/Pigeon.json#outputqueue-object) name and indicates if it is a [Normal Output Thread](#normal-output-threads) or a [Retry Output Thread](#retry-output-threads). |
| lastSenderThreadName | Indicates the name of [Sender Thread](#sender-threads) used for last attempt of sending of this `Output Message` - useful to find the corresponding log file. |
| insertTime | Date/time when this `Output Message` has been inserted (by [Input Thread](#input-threads) - during [splitting](#splitting). |
| lastSendTime | Date/time when last sending attempt has been performed. |
| exceptionString | If the status is `error`, this field will contain the exception stacktrace. |
| httpLogs | Array of [HTTP Logs](#http-logs) reflecting sending attempts. |

#### Output Message Statuses

* `new` - `Output Message` enqueued into the `Output Queue` by [Input Thread](#input-threads) and waiting to be dequeued by corresponding [Output Thread](#output-threads).
* `renewed` - indicates that `Pigeon` has identified this message to be outside of configured processing time model (e.g. it was in statuses `new` or `waiting during startup of `Pigeon` - or corresponding originating `Input Message` is in also status `renewed`) - and therefore it should be handled by [Retry Mechanism](#retries) directly.
Please see more details on `renewed` `Output Message` status in the [Main Thread](#main-thread) section and in the [Output Threads](#output-threads) section.
* `waiting` - [Output Thread](#output-threads) has passed the `Output Message` to [Sender Thread](#sender-threads)
* `sending` - [Sender Thread](#sender-threads) has started processing of this `Output Message`. This status includes remote network communication waiting over internet with external recipient system URL.
* `delivered` - final successful status of `Output Message` - received remote server HTTP status code `200` (`HTTP OK`) or `201` (`CREATED`)
* `failed_response` - final unsuccessful status of `Output Message` - received remote server HTTP status code other than `200` (`HTTP OK`) or `201` (`CREATED`) - e.g. `500` (`Internal Server Error`).
* `error` - non-recoverable exception in [Sender Thread](#sender-threads) - such [Output Plugin](https://github.com/INFINITE-TECHNOLOGY/PIGEON/wiki/Plugins#output-plugins) exception.
* `no_connection` - recoverable exception (`java.net.ConnectException`) - to be handled by [Retry Mechanism](#retries)

#### Output Message Status Transition Graph

![OutputMessageStatusTransitionGraph.png](https://i-t.io/Pigeon/documentation/images/OutputMessageStatusTransitionGraph.png)

### HTTP Logs

`HTTP Log` entity reflects an attempt to send [Output Message](#output-messages) to external URL.

Each individual HTTP request is reflected with a separate row (entity) in the `HTTP Logs` table.

It holds exhaustive data describing HTTP request and response, including bodies, headers, etc.

>❇ HTTP Logs are saved even if there `no_connection` status of [Outgoing Message](#outgoing-messages). Basically any network communication activity is reflected in this table.

| Field | Description |
|---------------|---------|
| id | Auto-generated internal ID |
| requestDate | Date/time when request was sent to external URL. |
| requestHeaders | HTTP headers as set by [Output Plugin](https://github.com/INFINITE-TECHNOLOGY/PIGEON/wiki/Plugins#output-plugins). Does **not** include HTTP Headers inserted by HTTP framework (e.g. `java.net`, `javax.net`, `AWS`) - e.g. `Authorization` header for `Basic auth`. |
| requestBody | Final actual HTTP Request content (body) - as set by [Output Plugin](https://github.com/INFINITE-TECHNOLOGY/PIGEON/wiki/Plugins#output-plugins) |
| method | HTTP method as set by [Output Plugin](https://github.com/INFINITE-TECHNOLOGY/PIGEON/wiki/Plugins#output-plugins) |
| url | Final actual URL as set by [Output Plugin](https://github.com/INFINITE-TECHNOLOGY/PIGEON/wiki/Plugins#output-plugins)|
| requestStatus | An HTTP communication-related subset of [Output Message Statuses](#output-message-statuses): `delivered`<br/>`failed_response`<br/>`no_connection`<br/>This status is propagated to parent [Output Message](#output-messages) |
| requestExceptionString | Connection-specific exception stacktrace (in case of statuses `no_connection` and certain `failed_response` cases - e.g. AWS) |
| responseDate | Date/time when response was received. Useful for troubleshooting of network latency/performance. |
| responseHeaders | All received response headers. |
| responseBody | Full received response content body. |
| responseStatus | HTTP Response Code (e.g. `200`, etc) |
| insertDate | Date/time when this record was inserted |
| outputMessage | Link to parent originating {Output Message](#output-messages) |
| senderThreadName | Actual [Sender Thread](#sender-threads) name which was used to send this HTTP request. |

## Threads

### Main Thread

`Pigeon` main thread corresponds to `Spring Boot App` main.

There is always 1 main thread.

It performs the following actions once each time during startup of `Pigeon`:

1) Set status of all [Input Messages](#input-messages) having status `new` to `renewed`.
This allocates such messages enqueued during a downtime of corresponding [Input Threads](#input-threads) or whole `Pigeon App` to be processed within [Retry](#retries) mechanism.<br/>
The reason is that during a `Pigeon` downtime there can be quite a large stack of queued messages accumulated - they should be processed separately from new messages enqueued after the end of `Pigeon` downtime.
2) Set status of all [Output Messages](#output-messages) having status `new` or `waiting` to `renewed`.
<br/>This is done due to same reasons as above.
3) Read [Pigeon.json](https://github.com/INFINITE-TECHNOLOGY/PIGEON/wiki/Pigeon.json) configuration file
4) Start [Input Threads](#input-threads) according to the configuration
5) Start [Output Threads](#output-threads) according to the configuration

### Input Threads

Each `Input Thread` corresponds (1 to 1) to a specific [Input Queue](https://github.com/INFINITE-TECHNOLOGY/PIGEON/wiki/Pigeon.json#inputqueue-object).

`Input Thread` runs infinitely until the `Pigeon` process is terminated externally.

Its main loop sequence performs the following steps:

Each N milliseconds as per `pollPeriodMilliseconds` parameter of the [Input Queue Configuration](https://github.com/INFINITE-TECHNOLOGY/PIGEON/wiki/Pigeon.json#inputqueue-object) in [Pigeon.json](https://github.com/INFINITE-TECHNOLOGY/PIGEON/wiki/Pigeon.json)):
1) Find [Input Messages](#input-messages) in statuses `new` and `renewed` and belonging to same [Input Queue](https://github.com/INFINITE-TECHNOLOGY/PIGEON/wiki/Pigeon.json#inputqueue-object) name using [findByInputQueueNameAndStatus](https://github.com/INFINITE-TECHNOLOGY/PIGEON/wiki/Pigeon-REST-API#findbyinputqueuenameandstatus) API.
2) For each found message apply [Duplicates prevention](#duplicates-prevention) check. Those messages failed the check are marked by end status `duplicate`.
3) For each non-duplicate message apply the [Splitting](#splitting) process
4) Dispatch `new` [Output Messages](#input-messages) to [Normal Output Thread](#normal-output-thread) directly `notifying` that thread.
(See [Retry Output Threads]($retry-output-threads) section below on explanation how `renewed` [Output Messages](#input-messages) are dispatched (polled)).

### Output Threads

Each [Input Thread](#input-thread) starts 1 [Normal Output Thread](#normal-output-thread) and optionally 1 [Retry Output Thread](#retry-output-threads) (if `maxRetryCount` parameter is `>0` in correponding [Output Queue Configuration](https://github.com/INFINITE-TECHNOLOGY/PIGEON/wiki/Pigeon.json#outputqueue-object) in [Pigeon.json](https://github.com/INFINITE-TECHNOLOGY/PIGEON/wiki/Pigeon.json)).

Therefore each `Output Thread` corresponds (1 (or 2 in case when [retries](#retries) are enabled) to 1) to a specific [Output Queue](https://github.com/INFINITE-TECHNOLOGY/PIGEON/wiki/Pigeon.json#outputqueue-object) within an [Input Queue](https://github.com/INFINITE-TECHNOLOGY/PIGEON/wiki/Pigeon.json#inputqueue-object).

Regardless of whether [retries](#retries) are enabled or not, upon startup the `Output Thread` starts a [Round Robin](https://github.com/INFINITE-TECHNOLOGY/PIGEON/blob/c421028e74e82e2b15a17f0bbd61117e9071d6dc/pigeon-lib/src/main/groovy/io/infinite/pigeon/other/RoundRobin.groovy) `N` number of [Sender Threads](#sender-threads), 
where `N` corresponds to `normalThreadCount` parameter of [Output Queue](https://github.com/INFINITE-TECHNOLOGY/PIGEON/wiki/Pigeon.json#outputqueue-object) configuration.

#### Normal Output Threads



#### Retry Output Threads

### Sender Threads

#### Sender Classes

## Concepts

### Bulk Upload

### Retries

### Duplicates prevention

### Splitting