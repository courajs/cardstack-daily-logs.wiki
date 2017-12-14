Trying to get the notifications dummy app running, and having some sort of trouble with `mock-auth`:
```
cardstack/indexers Unexpected error in _updateLoop Error: field "user" refers to missing related type "mock-users" +54ms
Error: field "user" refers to missing related type "mock-users"
    at validateRelatedTypes (/Users/aaron/dev/cardstack/packages/hub/schema-loader.js:132:17)
    at SchemaLoader.loadFrom (/Users/aaron/dev/cardstack/packages/hub/schema-loader.js:45:5)
    ...
```

I found that while the plugin loader loads the mock-auth module, and requires the mock-auth indexer, we're hitting the _updateLoop error before ever instantiating one. This is a problem, because the mock-auth's indexer is what exposes the schema for the mock-users type. It appears it is trying to validate schema, before having crawled all data sources for all schema.

What is the flow? There's `hub/indexers.js`, `hub/schema-loader.js`, `hub/schema/index.js`, `mock-auth/cardstack/indexer.js`

So, if I just comment out the validation, everything works. So, how can we move validation to a place where we collect the entire schema first?

What places use schema-loader#loadFrom, and thus trigger the validation?

```
🚀 packages$ git grep hub:schema-loader
ephemeral/service.js:  schemaLoader: 'hub:schema-loader'q
hub/indexers.js:  schemaLoader: 'hub:schema-loader',
hub/indexers/seeds.js:  schemaLoader: 'hub:schema-loader'
hub/node-tests/schema-auth-test.js:    loader = new Container(registry).lookup('hub:schema-loader');
hub/node-tests/schema-validation-test.js:    let loader = container.lookup('hub:schema-loader');
hub/schema/index.js:  schemaLoader: 'hub:schema-loader'
hub/writers.js:  schemaLoader: 'hub:schema-loader'
```

Ed says we could probably do a multi-pass thing to fix this validation. One quick data-source crawl, then validate the schema.
To find data-sources, I believe all we need is the bootstrap config. Yeah, the `data-sources` content type is in the bootstrap schema: https://github.com/cardstack/cardstack/blob/60f7834d43318538d707ecfd5a221789805869de/packages/hub/bootstrap-schema.js#L128

The list of "schema types" is hardcoded in `hub/schema-loader.js`, and some services request it via DI as `hub:schema-loader`: https://github.com/cardstack/cardstack/blob/60f7834d43318538d707ecfd5a221789805869de/packages/hub/schema-loader.js#L13

So, there is "a schema instance". This is an instance of the `Schema` class defined in `hub/schema/index.js`.

You can get the new schema resulting from a list of changes with [`Schema#applyChanges()`](https://github.com/cardstack/cardstack/blob/60f7834d43318538d707ecfd5a221789805869de/packages/hub/schema/index.js#L36). This will return itself if no schema changes were made, or a new instance if some of the schema documents were changed.

So, who uses this? We do want to validate schemas when we make them, as a schema with invalid cross-references should never be the canonical schema. But, we want to allow for temporarily invalid schema when we're crawling for all data sources.

I did find a workaround - I can just copy all the mock-auth schema, and paste it into the notification dummy app seeds. We will need to fix this kinda thing, but I want to make some progress on the live query stuff, and this issue is actually only popping up because of the dev-only mock auth stuff.