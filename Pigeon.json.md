# Pigeon.json

This page is about structure of main `Pigeon` configuration file - `Pigeon.json`.

For general information about `Pigeon` application please refer to [Pigeon main wiki page](https://github.com/INFINITE-TECHNOLOGY/PIGEON/wiki).

## Introduction

`Pigeon.json` is a primary configuration file for `Pigeon`.

It contains definition of `Input` and `Output` queues and their settings.

Each `Input` queue can have multiple destinations (URLs) - `Output` queues.

Each external server URL is represented by `Output` queue.

## Structure

`Pigeon.json` is deserialized using 