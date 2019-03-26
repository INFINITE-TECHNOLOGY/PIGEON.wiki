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

```json
{
  "inputQueues": []
}
```