Trying to get the notifications dummy app running, and having some sort of trouble with `mock-auth`:
```
cardstack/indexers Unexpected error in _updateLoop Error: field "user" refers to missing related type "mock-users" +54ms
Error: field "user" refers to missing related type "mock-users"
    at validateRelatedTypes (/Users/aaron/dev/cardstack/packages/hub/schema-loader.js:132:17)
    at SchemaLoader.loadFrom (/Users/aaron/dev/cardstack/packages/hub/schema-loader.js:45:5)
    ...
```