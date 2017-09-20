# Ed call
Do we need the proxy serverMiddleware? It's kinda nice just to ensure cross-origin by default.

For blocking serverMiddleware, we can do the same thing as testem

- [ ] Take out binding local version
- [ ] Add config to bind a local one

As I'm building the broccoli connector, think about how it might be started from either side in the future
Comments whether we're in containers or  not

`isElasticSearchReady` - use the promise API of superagent

Just use the elasticsearch client in the elasticsearch package

Add readiness/availability to docker-service feature api

Next - in `ember test` in basic-cardstack.

How you bring blockchain stuff - when self-hosting is easy, "blockchain people have been thinking about value exchange for a long time" - this is a real use case, not bullshit


# Workday notes
Ok, having a weird issue where ember-cli thinks it's successfully connecting to the hub, but the hub isn't seeing a connection. Not sure why.




