# Pigeon Architecture

>❗ This page describes technical details of Pigeon.<br/>
Please refer to [Pigeon.json](https://github.com/INFINITE-TECHNOLOGY/PIGEON/wiki/Pigeon.json) Wiki page for details on how to configure Pigeon.

- [Pigeon Architecture](#pigeon-architecture)
  * [Infrastructure Architecture Diagram](#infrastructure-architecture-diagram)
  * [Pigeon Architecture Diagram](#pigeon-architecture-diagram)
  * [Entities](#entities)
    + [Input Messages](#input-messages)
      - [Input Message Statuses](#input-message-statuses)
      - [Input Message Status Transition Graph](#input-message-status-transition-graph)
    + [Output Messages](#output-messages)
      - [Output Message Statuses](#output-message-statuses)
      - [Output Message Status Transition Graph](#output-message-status-transition-graph)
    + [HTTP Logs](#http-logs)
  * [Threads](#threads)
    + [Main Thread](#main-thread)
    + [Input Threads](#input-threads)
    + [Output Threads](#output-threads)
      - [Common sending enqueue](#common-sending-enqueue)
      - [Normal Output Threads](#normal-output-threads)
      - [Retry Output Threads](#retry-output-threads)
    + [Sender Threads](#sender-threads)
      - [Sender Classes](#sender-classes)
        * [SenderDefault](#senderdefault)
          + [io.infinite.pigeon.http.SenderDefaultHttp](#ioinfinitepigeonhttpsenderdefaulthttp)
          + [io.infinite.pigeon.http.SenderDefaultHttps](#ioinfinitepigeonhttpsenderdefaulthttps)
          + [io.infinite.pigeon.http.SenderDefaultHttpsUnsecure](#ioinfinitepigeonhttpsenderdefaulthttpsunsecure)
        * [io.infinite.pigeon.http.SenderAWS](#ioinfinitepigeonhttpsenderaws)
  * [Concepts](#concepts)
    + [Bulk Upload](#bulk-upload)
    + [Retries](#retries)
    + [Duplicates prevention](#duplicates-prevention)
    + [Splitting](#splitting)

<small><i><a href='http://ecotrust-canada.github.io/markdown-toc/'>Table of contents generated with markdown-toc</a></i></small>


## Infrastructure Architecture Diagram

<img src="https://lucid.app/publicSegments/view/734de62f-4720-404c-b5ba-65d416026168/image.png" width="75%" height="75%">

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
| queryParams | Query string URL parameters as passed with associated [Enqueue API call](https://github.com/INFINITE-TECHNOLOGY/PIGEON/wiki/Pigeon-REST-API#enqueue) used to enqueue this `input message`; Serialized as JSON Map. |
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

`Pigeon` main thread corresponds to `Spring Boot App` main thread.

Main purpose of `Main Thread` (despite its name) is limited to initialization and initial startup activities only, after which it finishes normally.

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

Main purpose of `Input Threads` is to perform the [Splitting](#splitting) process - dequeue the [Input Queue](https://github.com/INFINITE-TECHNOLOGY/PIGEON/wiki/Pigeon.json#inputqueue-object) and re-enqueue into [Output Queue](https://github.com/INFINITE-TECHNOLOGY/PIGEON/wiki/Pigeon.json#outputqueue-object).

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

Main purpose of `Output Threads` is to dequeue the [Output Queue](https://github.com/INFINITE-TECHNOLOGY/PIGEON/wiki/Pigeon.json#outputqueue-object) and distribute messages for sending into the [Sender Thread](#sender-threads) Round Robin.

Each [Input Thread](#input-thread) starts 1 [Normal Output Thread](#normal-output-thread) and optionally 1 [Retry Output Thread](#retry-output-threads) (if `maxRetryCount` parameter is `>0` in correponding [Output Queue Configuration](https://github.com/INFINITE-TECHNOLOGY/PIGEON/wiki/Pigeon.json#outputqueue-object) in [Pigeon.json](https://github.com/INFINITE-TECHNOLOGY/PIGEON/wiki/Pigeon.json)).

Therefore each `Output Thread` corresponds (1 (or 2 in case when [retries](#retries) are enabled) to 1) to a specific [Output Queue](https://github.com/INFINITE-TECHNOLOGY/PIGEON/wiki/Pigeon.json#outputqueue-object) within an [Input Queue](https://github.com/INFINITE-TECHNOLOGY/PIGEON/wiki/Pigeon.json#inputqueue-object).

Regardless of whether [retries](#retries) are enabled or not, upon startup the `Output Thread` starts a [Round Robin](https://github.com/INFINITE-TECHNOLOGY/PIGEON/blob/c421028e74e82e2b15a17f0bbd61117e9071d6dc/pigeon-lib/src/main/groovy/io/infinite/pigeon/other/RoundRobin.groovy) `N` number of [Sender Threads](#sender-threads) - see below sections on how this number is determined. 

`Output Thread` runs infinitely until `Pigeon` process is terminated externally, executing its main loop sequence as shown in the below sections.

#### Common sending enqueue

This process establishes the load balancing of the outbound sending traffic.

In simple words, it prevents "DDOS" of external URL by maintaining only a limited number of simulteneous external connections at the same time.

With an [Output Message] as an argument:
1) Pick next [Sender Thread](#sender-threads) from the `Sender Thread Round Robin` specific to this `Output Thread`.
2) Update the [Output Message](#output-messages) status to `waiting` and set its `setOutputThreadName` and `setLastSenderThreadName`.
3) Enqueue the argument [Output Message] into the `Sending Queue` of [Sender Thread](#sender-threads)
4) Notify the [Sender Thread](#sender-threads)

#### Normal Output Threads

Main loop sequence:

1) When notified by its parent [Input Thread](#input-threads) - `Normal Output Thread` will start to dequeue the messages in its corresponding [Output Queue](https://github.com/INFINITE-TECHNOLOGY/PIGEON/wiki/Pigeon.json#outputqueue-object)
2) For each above dequeued message perform the [Common sending enqueue](#common-sending-enqueue) process.

>❗ For `Normal Output Threads` number of Sender Threads corresponds to normalThreadCount parameter of Output Queue configuration.

#### Retry Output Threads

Rather than passively waiting for notification by [Input Thread](#input-threads), the `Retry Output Threads` actively scan for [Output Messages](#output-messages) in status `no_connection` to be [retried](#retries) for sending:
Each N milliseconds as per `pollPeriodMillisecondsRetry` parameter of the [Output Queue Configuration](https://github.com/INFINITE-TECHNOLOGY/PIGEON/wiki/Pigeon.json#outputqueue-object) in [Pigeon.json](https://github.com/INFINITE-TECHNOLOGY/PIGEON/wiki/Pigeon.json)):
1) First `Retry Output Thread` calculates `maxLastSendDate` based on `resendIntervalSeconds` parameter of [Output Queue Configuration](https://github.com/INFINITE-TECHNOLOGY/PIGEON/wiki/Pigeon.json#outputqueue-object) in [Pigeon.json](https://github.com/INFINITE-TECHNOLOGY/PIGEON/wiki/Pigeon.json))
This prevents resending same [Output Message](#output-messages) more frequently than a specified value.
2) Find [Output Messages](#output-messages) with `lastSendTime` less than `maxLastSendDate` calculated above.
<br/>Additionally `attemptsCount` should not exceed `maxRetryCount` parameter of [Output Queue Configuration](https://github.com/INFINITE-TECHNOLOGY/PIGEON/wiki/Pigeon.json#outputqueue-object) in [Pigeon.json](https://github.com/INFINITE-TECHNOLOGY/PIGEON/wiki/Pigeon.json)).
<br/>Only statuses `no_connection` and `renewed` are considered for [retrying](#retries).
3) For each above found message perform the [Common sending enqueue](#common-sending-enqueue) process.

>❗ For `Retry Output Threads` the number of [Sender Threads](#sender-threads) corresponds to `retryThreadCount` parameter of [Output Queue](https://github.com/INFINITE-TECHNOLOGY/PIGEON/wiki/Pigeon.json#outputqueue-object) configuration.

### Sender Threads

Main purpose of `Sender Thread` is the dispatching of the [Output Message](#output-messages) to [Sender Class](#sender-classes) in parallel fashion - to be delivered to external URL in appropriate format.

> ❇ Outgoing Message format conversion ([Output Plugin](https://github.com/INFINITE-TECHNOLOGY/PIGEON/wiki/Plugins#output-plugins) application) happens in `Sender Threads`.

Sender Class name is defined in `senderClassName` parameter of the [Output Queue Configuration](https://github.com/INFINITE-TECHNOLOGY/PIGEON/wiki/Pigeon.json#outputqueue-object) in [Pigeon.json](https://github.com/INFINITE-TECHNOLOGY/PIGEON/wiki/Pigeon.json))

Each `Sender Thread` belongs to the `Sender Threads Round Robin` of a specific [Output Thread](#output-threads).

Therefore number of established remote connections per [Output Queue](#output-queue) equals to size of `Sender Threads Round Robin` within [Output Thread](#output-threads) corresponding to this [Output Queue](#output-queue):
* `normalThreadCount` parameter of [Output Queue](https://github.com/INFINITE-TECHNOLOGY/PIGEON/wiki/Pigeon.json#outputqueue-object) configuration.
* `retryThreadCount` parameter of [Output Queue](https://github.com/INFINITE-TECHNOLOGY/PIGEON/wiki/Pigeon.json#outputqueue-object) configuration

`Sender Thread` does not alter the outgoing HTTP message (except adding the `Authorization` and some other header).

Each `Sender Thread` has its own internal in-memory [Output Message](#output-messages) queue - it is supplied by [Output Thread](#output-threads) (in a Round Robin manner) and is consumed by the `Sender Thread` itself.

Main loop sequence:

1) When notified by its parent [Output Thread](#output-threads) - `Sender Thread` will start to dequeue the messages in its corresponding internal queue
2) Apply [Output Plugin](https://github.com/INFINITE-TECHNOLOGY/PIGEON/wiki/Plugins#output-plugins)
3) For each above dequeued message pass it to the [Sender Class](#sender-classes) for sending.
4) Save [HTTP Logs](#http-logs)

#### Sender Classes

`Sender Classes` handle HTTP network connectivity and infrastructure mechanics such as Authentication and Authorization claiming.

It is possible to use custom `Sender Classes` by extending `io.infinite.pigeon.http.SenderAbstract` class and placing the JAR in the `libs` directory.

All `Sender Classes` have access to `httpProperties` parameter of corresponding [Output Queue Configuration](https://github.com/INFINITE-TECHNOLOGY/PIGEON/wiki/Pigeon.json#outputqueue-object) in [Pigeon.json](https://github.com/INFINITE-TECHNOLOGY/PIGEON/wiki/Pigeon.json)), allowing externalized configuration.

##### SenderDefault

`SenderDefault` child classes use `java.net` and `javax.net` HTTP implementation.

They use common supported configuration settings and differ only in TLS handling.

Supported `httpProperties` configuration (via [Output Queue Configuration](https://github.com/INFINITE-TECHNOLOGY/PIGEON/wiki/Pigeon.json#outputqueue-object) in [Pigeon.json](https://github.com/INFINITE-TECHNOLOGY/PIGEON/wiki/Pigeon.json)):

|Parameter|Comment|
|-|-|
|proxyHost|Proxy Host (if empty - no proxy is used)|
|proxyPort|Proxy Port|
|connectTimeout|Connection timeout in milliseconds, default 15000|
|readTimeout|Read timeout in milliseconds, default 15000|
|basicAuthEnabled|true or false - to control if `Authorization` header with basic authentication is sent|
|username|Basic auth username; required when `basicAuthEnabled`=`true`.|
|password|Basic auth password; required when `basicAuthEnabled`=`true`.|

###### io.infinite.pigeon.http.SenderDefaultHttp

Supports `http` schema.

>❗ Only `http` URLs are supported by this `Sender Class`.

###### io.infinite.pigeon.http.SenderDefaultHttps

Supports `http` schema with standard JVM validations.

>❇  Only `https` URLs are supported by this `Sender Class`.

###### io.infinite.pigeon.http.SenderDefaultHttpsUnsecure

Supports `http` schema without server certificate validation (supports self-signed server certificates and certificates with domain name mismatch).

>❗ Use this class only for testing purposes. **DO NOT USE ON PRODUCTION**.

>❇ Only `https` URLs are supported by this `Sender Class`.

##### io.infinite.pigeon.http.SenderAWS

This class uses `AWS Java SDK`.

It is mainly intended to connect to AWS, but can be used as a normal AWS protocol as well.

>❇ `AWS v4 Signature` authentication is enforced in this class.

Supported `httpProperties` configuration (via [Output Queue Configuration](https://github.com/INFINITE-TECHNOLOGY/PIGEON/wiki/Pigeon.json#outputqueue-object) in [Pigeon.json](https://github.com/INFINITE-TECHNOLOGY/PIGEON/wiki/Pigeon.json)):

|Parameter|Comment|
|-|-|
|proxyHost|Proxy Host (if empty - no proxy is used)|
|proxyPort|Proxy Port|
|awsAccessKey|External AWS service `access key` as shared by the external application maintainers.|
|awsSecretKey|External AWS service `secret key` as shared by the external application maintainers.|
|awsServiceName|External AWS `service name` as shared by the external application maintainers. E.g. `execute-api`.|
|awsResourceName|External AWS service `resource path` as shared by the external application maintainers. E.g. `notification`.|
|awsRegion|External AWS service `region` as shared by the external application maintainers. E.g. `ap-southeast-1`.|

## Concepts

### Bulk Upload

Bulk Upload can be achieved by importing data directly into the [Input Messages](#input-messages) DB table, e.g. from `MS Excel`.

[Input Threads](#input-threads) do not differentiate between [Input Messages](#input-messages) enqueued using [Enqueue REST API](https://github.com/INFINITE-TECHNOLOGY/PIGEON/wiki/Pigeon-REST-API#enqueue) and inserted into the table in a different way.

Please refer to your DB documentation on how to import data into the table (`Input Messages` are stored in `messages` table - you need to use it).

Same fields are important for inserted rows as during [Enqueue](https://github.com/INFINITE-TECHNOLOGY/PIGEON/wiki/Pigeon-REST-API#enqueue) request.

Please refer to [InputMessage.groovy](https://github.com/INFINITE-TECHNOLOGY/PIGEON/blob/990472030a4cdaca34904e79ff6393162baecaa9/pigeon-lib/src/main/groovy/io/infinite/pigeon/springdatarest/entities/InputMessage.groovy) source code for mapping of the fields into DB column names.

### Retries

`Pigeon` uses a simplified `Retry` concept:
* Retry is performed when connection to remote host could not be established (`connectTimeout` parameter of [SenderDefault](https://github.com/INFINITE-TECHNOLOGY/PIGEON/wiki/Pigeon-Architecture#senderdefault) is undefined).
* Retry is performed when establishing a connection to remote host has timed out (`connectTimeout` parameter of [SenderDefault](https://github.com/INFINITE-TECHNOLOGY/PIGEON/wiki/Pigeon-Architecture#senderdefault) is defined and passed unsuccessfully).

>❇ In simple words, `retry` is performed **only** when there is a guarantee that remote server did not receive the message or its portions. This is done to prevent duplicate transmission of the same message when it is unknown if the message has reached remote host.

>❗ Retry is **not** performed when:
* [SenderAWS](https://github.com/INFINITE-TECHNOLOGY/PIGEON/wiki/Pigeon-Architecture#ioinfinitepigeonhttpsenderaws) is used (`Pigeon` implementation doesn't support AWS retries at the moment - it may be added in future)
* Socket write and read timeouts (when connection has already been established) - as there is no abstract acknowledgement/correlation ID protocol-agnostic mechanism possible.
* `Pigeon` does not support remote system making call to `Pigeon` back with receipt acknowledgement
* `Pigeon` does not make status inquiries for questionable delivery cases - all such cases are marked as `error`.
* If there is a `proxy` on the network route to the remote host - `Pigeon` may consider the connection established when in fact it is only established with a `proxy` server. In this situation `retries` will not be performed, even if the actual server is down.
* At the moment HTTP Response Code `503 - Service Unavailable` with `retry-after` response header is not supported by `Pigeon Retry` mechanism. However this support may be added in future.

`Retry` mechanism is controlled by the below parameters in the [Output Queue Configuration](https://github.com/INFINITE-TECHNOLOGY/PIGEON/wiki/Pigeon.json#outputqueue-object):
* `retryThreadCount`
* `maxRetryCount`
* `resendIntervalSeconds`

Please refer to [Pigeon.json documentation](https://github.com/INFINITE-TECHNOLOGY/PIGEON/wiki/Pigeon.json) for details on these parameters.

### Duplicates prevention

`Pigeon` prevents distribution of [Input Messages](#input-messages) [enqueued](https://github.com/INFINITE-TECHNOLOGY/PIGEON/wiki/Pigeon-REST-API#enqueue) with duplicate `externalId`.

The `externalId` should be unique for [Input Messages](#input-messages) [enqueued](https://github.com/INFINITE-TECHNOLOGY/PIGEON/wiki/Pigeon-REST-API#enqueue) from the same `sourceName` and within same `inputQueueName`.

The check is controlled by `disableDuplicateChecks` property in [application.properties](https://github.com/INFINITE-TECHNOLOGY/PIGEON/wiki#applicationproperties) (only for [Enqueue Rest API](https://github.com/INFINITE-TECHNOLOGY/PIGEON/wiki/Pigeon-REST-API#enqueue) - when this property is enabled the `externalId` becomes optional parameter for `enqueue` Rest API calls - and therefore the `duplication` check is not performed for such messages.

>❇ When `Pigeon` [Input Thread](#input-threads) ("splitter") finds that a newly enqueued [Input Message](#input-messages) `externalId` already exists for same `sourceName` and `inputQueueName` - it marks its status as `duplicate` and does not propagate (split) it to [Outgoing Messages](#outgoing-messages).

>❗ `Pigeon` does not perform duplicate check for:
* [Outgoing Messages](#outgoing-messages) - outgoing messages are considered already "clean".
* [Bulk Uploaded](#bulk-upload) [Input Messages](#input-messages)

### Splitting

`Splitting` is performed by [Input Threads](#input-threads) (which are also called "splitter threads").

Each individual [Input Queue](https://github.com/INFINITE-TECHNOLOGY/PIGEON/wiki/Pigeon.json#inputqueue-object) has a one dedicated [Input Thread](#input-threads) that scans for new [Input Messages](#input-messages).

Each new [Input Message](#input-messages) is then taken as a basis to produce one or more [Output Messages](#output-messages).

[Input Thread](#input-threads) produces a single [Ouput Message](#output-messages) per [Output Queue](https://github.com/INFINITE-TECHNOLOGY/PIGEON/wiki/Pigeon.json#outputqueue-object), linked to corresponding [Input Queue](https://github.com/INFINITE-TECHNOLOGY/PIGEON/wiki/Pigeon.json#inputqueue-object) of the [Input Thread](#input-thread).

`Splitting` happens only after [Duplicates prevention](#duplicates-prevention) check is successful on the [Input Message](#input-message).