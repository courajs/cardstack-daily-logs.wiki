# Today's goal
Get the current container stuff integrated in `master` behind a feature flag

# Workday notes

## Todo:
- [x] Get basic-cardstack running with master hub (?)
- [x] Add `--containerized` flag to `bin/server.js` (just logs something though)
- [x] `makeServer` listens for ember-cli to shut down properly
- [ ] `CONTAINERIZED_HUB= ember serve` doesn't create the broccoli connector
- [ ] ember serve creates the proxy instead of instantiating the hub
- [ ] ember serve starts the `cardstack-app` container and sends the heartbeat
- [ ] hub creates network and starts elasticsearch

Run natively, to make sure I haven't broken old usage:
```
cd /Users/aaron/dev/basic-cardstack; CARDSTACK_SESSIONS_KEY=TK+9lwT7Xx3gwZgHRptuqfg+vB37C5HNyb+We3Cd00c= node node_modules/@cardstack/hub/bin/server.js cardstack/seeds/development -d
```
And containerized:
```
docker run -it --rm --publish 3000:3000 --publish 6785:6785 --mount type=bind,src=/Users/aaron/dev/cardstack/packages/hub,dst=/hub/app/node_modules/@cardstack/hub --mount type=bind,src=/var/run/docker.sock,dst=/var/run/docker.sock -e CARDSTACK_SESSIONS_KEY=TK+9lwT7Xx3gwZgHRptuqfg+vB37C5HNyb+We3Cd00c= cardstack-app
```

Ok, so I pushed my work yesterday. It failed the Travis build, because I used `console.log`. Instead I have to use the logging system.

You get a logger from `plugin-utils/logger.js`. There are five logging levels:
- `error`: Definitely a problem that needs to be addressed
- `warn`: Might be a problem that needs to be addressed (and will fail the test suite if you didn't explicitly expect it)
- `info`: Probably helpful even in production logs
- `debug`: Good stuff to see while you're developing
- `trace`: Stupidly verbose for when you want to comb through the logs in excruciating detail to fix a bug

