# Pigeon.json

This page is about structure of main `Pigeon` configuration file - `Pigeon.json`.

For general information about `Pigeon` application please refer to [Pigeon main wiki page](https://github.com/INFINITE-TECHNOLOGY/PIGEON/wiki).

> ❗ Refer to a self-explanatory [sample Pigeon.json](https://github.com/INFINITE-TECHNOLOGY/PIGEON_PLUGINS/blob/master/src/conf/Pigeon.json) for a quick pick-up.

## Introduction

`Pigeon.json` is a primary configuration file for `Pigeon`.

It contains definition of `Input` and `Output` queues and their settings.

Each `Input` queue can have multiple destinations (URLs) - `Output` queues.

Each external server URL is represented by `Output` queue.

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
| name                   | String | n/a           | Name of the Input Queue. Defines the name of the corresponding Input Thread (appending `_INPUT`" in the end). Example: `SMSGlobal`                                              |
| pollPeriodMilliseconds | Number | 500           | If `bulkUpload` is on - this will define the period of polling  data from `messages` table (`InputMessage` entity) by the Input Thread.                                    |
| outputQueues           | Array  | n/a           | Array of `OutputQueue` objects - the corresponding Input Thread will  spawn as many Output Threads as defined in this array. Please refer to `OutputQueue` section for details. |
| bulkUpload         | Boolean| true          | If enabled, Pigeon will start as many `Input Threads` as `InputQueues` are defined. If disabled - the `InputQueue` configuration is just used by `enqueue` REST API.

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