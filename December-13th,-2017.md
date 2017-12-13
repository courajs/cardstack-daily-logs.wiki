Trying to get the notifications dummy app running, and having some sort of trouble with `mock-auth`:
```
cardstack/indexers Unexpected error in _updateLoop Error: field "user" refers to missing related type "mock-users" +54ms
Error: field "user" refers to missing related type "mock-users"
    at validateRelatedTypes (/Users/aaron/dev/cardstack/packages/hub/schema-loader.js:132:17)
    at SchemaLoader.loadFrom (/Users/aaron/dev/cardstack/packages/hub/schema-loader.js:45:5)
    ...
```

I found that while the plugin loader loads the mock-auth module, and requires the mock-auth indexer, we're hitting the _updateLoop error before ever instantiating one. This is a problem, because the mock-auth's indexer is what exposes the schema for the mock-users type. It appears it is trying to validate schema, before having crawled all data sources for all schema.