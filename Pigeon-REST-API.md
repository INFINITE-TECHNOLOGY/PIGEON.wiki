# Pigeon REST API

## `enqueue`

| Key | Value |
|---------------|---------|
| Purpose | Inserts (saves) a new [Input Message](https://github.com/INFINITE-TECHNOLOGY/PIGEON/wiki/Pigeon-Architecture#input-messages) entity - enqueues an original message for splitting and subsequent distribution to external URLs |
| URL Example | http://localhost:8089/pigeon/enqueue?source=postman&endpoint=SELF_TEST_ECHO&txn_id=11 |
| Supported HTTP Methods | POST |
| Supported Content-types | JSON, YAML |
| Request Body format | Free-form text format (XML, JSON, YAML, text or any other) - to be interpreted/parsed (if needed) by the [Output Plugin](https://github.com/INFINITE-TECHNOLOGY/PIGEON/wiki/Plugins#output-plugins) and served as source of data to construct outgoing HTTP Message within the plugin.|


## `inputMessages`

### `findByInputQueueNameAndStatus`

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