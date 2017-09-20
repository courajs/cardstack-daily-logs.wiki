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

After adding a bunch of logging and stuff, it seems like what is happening is that the client (ember) thinks it's connected successfully:
  1. `let hub = new nsocket.NsSocket()` did not throw
  2. `hub.connect(6785)` did not throw
  3. `hub.send('ping')` did not throw
  4. the error handler we added between 1 and 2 never fired.

But, the server never is notified of a connection. (We never see "connection established from ember-cli")

Thought - maybe the error handler is placed on the socket or something, so I should add the handler after connecting?

It looks like the socket is quickly closed for some reason, but appears not to be a transmission error:
```
waiting for hub ready message
socket connect event: {}
socket readable event: {}
socket finish event: {}
socket pipe event: {}
socket end event: {}
socket close event: { '0': false }
```

This `nssocket` library is pretty hard to understand, due in part to how it uses Lazy on sockets somehow. I don't really get it.



