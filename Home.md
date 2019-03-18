# Infinite Technology ∞ Pigeon 🕊

> Post **`pigeons`** have been (and sometimes still are) extensively used for quick delivery of paper-based messages (such as text, drawings, maps) - thus the project name: **`Pigeon`**.

## Purpose

Pigeon is an end-user server application (HTTP Message Broker) designed for distribution of text messages in HTTP format.

## In short

Pigeon allows to:

* Accept a text message in a free format (it can be anything - XML, JSON, TLV, Base64, etc) from external source using "enqueue" REST API or direct DB insert by external app
* Convert it into one or more HTTP messages with a specified body/query string parameters using one of the Plugins (written in Groovy Script)
  - HTTP message attributes such as Headers, Body, URL are controlled by the Plugin and there are no constraints on the produced output (as long as it within allowed HTTP format boundaries)
* Send the resulting HTTP messages ansynchronously to one or more recipients (URLs) using a variety of HTTP connection and authentication mechanisms (such as AWS v4 signature)
* If needed retry sending the message several times

## Features

### Extensibility

Pigeon supports programmability extension in a form of user-defined Plugins written using Groovy script.

#### Plugins

The below types of plugins are supported.

##### Output plugins

Output plugins are used to convert a free-form enqueued text message into an HTTP message.

Output plugins have full control on the resulting HTTP body, headers and URL.

Example output plugin: [SMSGlobal plugin]()

## Installation

### Download jar

1. Open latest version of `pigeon-app` on Bintray:

[ ![Download](https://api.bintray.com/packages/infinite-technology/m2/pigeon-app/images/download.svg) ](https://bintray.com/infinite-technology/m2/pigeon-app/_latestVersion)

2. On the same page scroll down to the `Downloads` section
3. Click on `pigeon-app-<version>.jar` to start the download
