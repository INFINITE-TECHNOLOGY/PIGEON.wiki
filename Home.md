# Infinite Technology ♾ Pigeon 🕊

## Purpose

Pigeon is an HTTP Message Broker.

It allows to:
* Accept a textual message in a **free format** (it can be anything - XML, JSON, TLV, Base64, etc) from external source using "enqueue" REST API
* Convert it into one or more HTTP messages with a specified body/query string parameters using appropriate Plugins
  - HTTP message attributes such as Headers, Body, URL are controlled by the Plugin and there are **no constraints** on the produced output (as long as it within allowed HTTP format boundaries)
* Dispatch the resulting HTTP messages ansynchronously towards one or more recipients (URLs) using a variety of HTTP connection and authentication mechanisms (such as AWS v4 signature)
* If needed retry sending the message several times

## Features

### Extensibility

Pigeon supports user-defined Programmability extensions in a form of Plugins written using Groovy script.\
The below types of plugins are supported.

#### Output plugins

Output plugins are used to convert a free-form enqueued textual message into an HTTP message.\
Output plugins have full control on the resulting HTTP body, headers and URL.\
Example output plugin: [SMSGlobal plugin]()