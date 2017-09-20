# Today's goal
Get the current container stuff integrated in `master` behind a feature flag

# Workday notes

## Todo:
- [x] Get basic-cardstack running with master hub (?)
- [x] Add `--containerized` flag to `bin/server.js` (just logs something though)
- [x] `makeServer` listens for ember-cli to shut down properly
- [x] `CONTAINERIZED_HUB= ember serve` doesn't create the broccoli connector
- [x] ember serve doesn't instantiate the hub
- [x] ember serve starts the `cardstack-app` container and sends the heartbeat
- [x] ember serve creates a proxy to the hub container
- [x] hub creates network and starts elasticsearch
  - [x] ~~good~~ better process exit error handling

Run natively, to make sure I haven't broken old usage:
```
cd /Users/aaron/dev/basic-cardstack; DEBUG=cardstack/* CARDSTACK_SESSIONS_KEY=TK+9lwT7Xx3gwZgHRptuqfg+vB37C5HNyb+We3Cd00c= node node_modules/@cardstack/hub/bin/server.js cardstack/seeds/development -d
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

Ok, I got rid of all my console logs. Now this build should pass on travis.

In the meantime, I'll move on to the ember-cli side of things.

```
cd /Users/aaron/dev/basic-cardstack; CONTAINERIZED_HUB= ember serve
```

Alright, got distracted because I realized you get no logging by default if you don't specify the DEBUG env var. I added some to the commands above.

So, I lowered the heartbeat timeout, and I started to see the server shut down really soon after startup. It seems that the broccoli build never yields the event loop, which means my setInterval for the heartbeat was getting delayed. I saw a gap of 4.7 seconds between 2 runs. I guess our timeout should be more than 5 seconds? This will get longer and longer for bigger apps though. But a longer and longer timeout means cleanup is slower and slower. How do we take care of that? For now, I'll just make it a longer timeout.

Ok, things are pretty much working! I do want to clean things up around spawned process output though. Right now I'm just using `{stdio: 'inherit'}` for all spawned docker processes. This means any error will show up in the logs, but it also litters the logs with random container ids and stuff with no context. Really we just want to show the output in case of a failure. Maybe we can use `child_process.exec` instead of spawn to make it easier?

I just learned about `util.promisify`! Pretty sweet! Works with a lot of native node APIs (even setTimeout, via util.promisify.custom).

Now I'm digging in a little bit to how `debug` works with multi-line strings. Can log a `stdout` from a child process, or a stack trace, and have it look nice?

Here are all the spawns that happen:
- docker network create
  - warn if the 
- docker network attach hub
- docker network detach hub
- docker network destroy
- docker run elasticsearch
- docker stop elasticsearch
- (exec) docker ps -q for elasticsearch id

I'm thinking maybe we should use promisified `execFile`? It has a promise version, and makes it easy to get output. Not sure quite how rejection works with output. Turns out it's an Error object, with some extra properties (`code`, `killed`, `signal`, `stdout`, and `stderr`) which are all pretty useful.
```js
const execFile = require('util').promisify(require('child_process').execFile);
async function go() {
  try {
    await execFile('docker', ['asdf']);
  } catch (error) {
    console.log('out:', error.stdout);
    console.log('err:', error.stderr);
    console.log('error:', error);
  }
}
go();
```

The promisified execs actually worked really well I think!

Ok. We're good! Now I should do an alpha release so that `basic-cardstack` works out of the box. Then I can PR.
Ooh - I should publish the `cardstack/elasticsearch` docker image, or change it to the published `:dev` one.

Looks like we also need to make sure orchestrator doesn't get required on travis, since it uses node 8 features? I'm pretty sure the cardstack/hub container is using better than node 8.


# Random thoughts
- We should pass the `DEBUG` and `DEBUG_LEVEL` environment variables through into the hub container
- We should default `DEBUG` and `DEBUG_LEVEL` well for dev and prod
- How do we handle long broccoli builds blocking the heartbeat?
- I feel like the logger should put the level of the message in the output. Current:
```
Wed, 20 Sep 2017 01:56:48 GMT cardstack/orchestrator Error creating docker network
```
Better(?):
```
Wed, 20 Sep 2017 01:56:48 GMT cardstack/orchestrator (warn) Error creating docker network:
```
- A pending `serverMiddleware` hook prevents ember-cli shutdown, even from ctrl-c. Frustrating when ember-cli doesn't stop when you ask it to.