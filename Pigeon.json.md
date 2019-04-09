# Pigeon.json

This page is about structure of main `Pigeon` configuration file - `Pigeon.json`.

For general information about `Pigeon` application please refer to [Pigeon main wiki page](https://github.com/INFINITE-TECHNOLOGY/PIGEON/wiki).

> ❗ Refer to a self-explanatory [sample Pigeon.json](https://github.com/INFINITE-TECHNOLOGY/PIGEON_PLUGINS/blob/master/src/conf/Pigeon.json) for a quick pick-up.

## Contents

- [Pigeon.json](#pigeonjson)
  * [Contents](#contents)
  * [Introduction](#introduction)
  * [Structure](#structure)
    + [`Configuration` object](#-configuration--object)
    + [`InputQueue` object](#-inputqueue--object)
    + [`OutputQueue` object](#-outputqueue--object)

<small><i><a href='http://ecotrust-canada.github.io/markdown-toc/'>Table of contents generated with markdown-toc</a></i></small>


## Introduction

`Pigeon.json` is a primary configuration file for `Pigeon`.

It contains definition of `Input` and `Output` queues and their settings.

Each `Input` queue can have multiple destinations (URLs) - `Output` queues.

Each external server URL is represented by `Output` queue.

> ❗ It is needed to restart Pigeon to apply any changes in `Pigeon.json`.

## Structure

`Pigeon.json` is deserialized using [jackson](https://github.com/FasterXML/jackson).

### `Configuration` object

`Configuration` is the root object in the `Pigeon.json`.

`Configuration` JSON object corresponds to the structure of [io.infinite.pigeon.conf.Configuration](https://github.com/INFINITE-TECHNOLOGY/PIGEON/blob/master/pigeon-lib/src/main/groovy/io/infinite/pigeon/conf/Configuration.groovy) Class.

It contains an array of `InputQueue` objects:

| Field                  | Type   | Default value | Description                                                                                                                                                                     |
|------------------------|--------|---------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| inputQueues            | Array (InputQueue) | n/a           | Array of `InputQueue` objects - `Pigeon` will spawn as many Input Threads as defined in this array (if `bulkUpload` is `true`). Please refer to `InputQueue` section for details.|

```json
{
  "inputQueues": []
}
```

### `InputQueue` object

`InputQueue` JSON object corresponds to the structure of [io.infinite.pigeon.conf.InputQueue](https://github.com/INFINITE-TECHNOLOGY/PIGEON/blob/master/pigeon-lib/src/main/groovy/io/infinite/pigeon/conf/InputQueue.groovy) Class.

Effectively `InputQueue` represents a group of `OutputQueue` objects.

If `bulkUpload` is set to `true` - each `InputQueue` defined under the `Configuration` spawns [Input Thread](https://github.com/INFINITE-TECHNOLOGY/PIGEON/wiki/Pigeon-Architecture#input-threads).

If `bulkUpload` is set to `false` the `InputQueue` configuration is just used by [enqueue](https://github.com/INFINITE-TECHNOLOGY/PIGEON/wiki/Pigeon-REST-API#enqueue) API.

For more information refer to [Bulk Upload](https://github.com/INFINITE-TECHNOLOGY/PIGEON/wiki/Pigeon-Architecture#bulk-upload) documentation.

`InputQueue` contains the following fields:

| Field                  | Type   | Default value | Description                                                                                                                                                                     |
|------------------------|--------|---------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| name                   | String | n/a           | Name of the Input Queue. Defines the name of the corresponding Input Thread (appending `_INPUT` in the end). Example: `SMSGlobal`                                              |
| pollPeriodMilliseconds | Number | 500           | If `bulkUpload` is on - this will define the period of polling  data from `messages` table (`InputMessage` entity) by the Input Thread.                                    |
| outputQueues           | Array  | n/a           | Array of `OutputQueue` objects - the corresponding Input Thread will  spawn as many Output Threads as defined in this array. Please refer to `OutputQueue` section for details. |
| bulkUpload         | Boolean| true          | If enabled, Pigeon will start as many `Input Threads` as `InputQueues` are defined. If disabled - the `InputQueue` configuration is just used by `enqueue` REST API.
| enabled | Boolean | true | If disabled, this configuration item is skipped completely. |

```json
{
  "name": "SMSGlobal",
  "pollPeriodMilliseconds": 500,
  "bulkUpload": true,
  "outputQueues": []
}
```

### `OutputQueue` object

`OutputQueue` JSON object corresponds to the structure of [io.infinite.pigeon.conf.OutputQueue](https://github.com/INFINITE-TECHNOLOGY/PIGEON/blob/master/pigeon-lib/src/main/groovy/io/infinite/pigeon/conf/OutputQueue.groovy) Class.

In all cases the `OutputQueue` defines the settings on how the message is delivered to its final recipient (external server), such as URL, format, number of retries, etc.

In case of Bulk Upload - [Input Thread](https://github.com/INFINITE-TECHNOLOGY/PIGEON/wiki/Pigeon-Architecture#input-threads) starts as many [Output Threads](https://github.com/INFINITE-TECHNOLOGY/PIGEON/wiki/Pigeon-Architecture#output-threads) as
it is defined in the `outputQueues` array.

Additionally in case of Bulk Upload, `OutputQueue` object defines size of [Sender Thread](https://github.com/INFINITE-TECHNOLOGY/PIGEON/wiki/Pigeon-Architecture#sender-threads) Pool.

| Field                  | Type   | Default value | Description                                                                                                                                                                     |
|------------------------|--------|---------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| name                   | String | n/a           | Name of the Output Queue. Defines the name of the corresponding Input Thread (appending `_OUTPUT` and optionally `_RETRY` in the end). Example: `SMSGlobalActual` and `SMSGlobalClosedLoop`|
| url | String | n/a | External recipient server URL. Example: "https://api.smsglobal.com/http-api.php"|
| maxRetryCount | Number | 0 | Identifies the maximum number of retry attempts to resend an individual message when external server connection can't be established. For more details refer to [Retries](https://github.com/INFINITE-TECHNOLOGY/PIGEON/wiki/Pigeon-Architecture#retries) documentation.|
| resendIntervalSeconds | Number | 86400 | Defines the minium timespan between attempts of resending of an individual message (in case of retry).
| normalThreadCount | Number | 4 | In case of Bulk Upload, identifies the size of primary `Sender Thread` pool, used for the first attempt of sending. |
| retryThreadCount | Number | 0 | In case of Bulk Upload, identifies the size of secondary `Sender Thread` pool, used for the subsequent attempts of resending (in case of retry). |
| conversionModuleName | String | n/a | Name of [Output Plugin](https://github.com/INFINITE-TECHNOLOGY/PIGEON/wiki/Plugins#output-plugins) used for converting input HTTP message into outgoing HTTP message |
| senderClassName | String | n/a | Fully qualified name of Java class extending [io.infinite.pigeon.http.SenderAbstract](https://github.com/INFINITE-TECHNOLOGY/PIGEON/blob/master/pigeon-lib/src/main/groovy/io/infinite/pigeon/http/SenderAbstract.groovy) class. <br/>Refer to [Sender Classes](https://github.com/INFINITE-TECHNOLOGY/PIGEON/wiki/Pigeon-Architecture#sender-classes) for details and available implementations. <br/>This parameter defines HTTP Security behavior selection - e.g. HTTP, HTTPS, usage of Basic Authorization or Amazon v4 signing.|
| pollPeriodMillisecondsRetry | Number | 60000 | Applies only for Retry `Output Threads`. Defines how often `Output Thread` scans Pigeon DB for messages that need to be resent (to retry sending attempt in case of eligible failure).
| httpProperties | Map<String, Object> | n/a | These are settings specific and available to be consumed by each individual `Sender Class` implementation. Defines such settings as credentials, HTTP headers, etc. Refer to description of individual `Sender Classes` for list of accepted parameters. |
| extensions | Map<String, Object> | n/a | These are settings specific and available to be consumed by each individual `Output Plugin`. Defines such settings as enabling sections of content to be delivered. Refer to description of individual `Output Plugin` for list of accepted parameters. |
| enabled | Boolean | true | If disabled, this configuration item is skipped completely. |


```json
{
  "name": "SELF_TEST_ECHO_HTTP",
  "url": "http://localhost:8089/pigeon/plugins/input/rest/EchoTest?format=yaml",
  "maxRetryCount": 0,
  "normalThreadCount": 4,
  "retryThreadCount": 0,
  "conversionModuleName": "PASSTHROUGH_POST.groovy",
  "senderClassName": "io.infinite.pigeon.http.SenderDefaultHttp",
  "httpProperties": {
    "contentType": "application/json"
  }
}
```