# Today's goal
Get container stuff integrated with `master` behind a feature flag, and open a PR

# Workday notes
I'm "streaming" today! Not actually streaming, just recording a video. But the idea is it would be really cool to have a regular stream of Cardstack development, so I'm testing it out and getting in the habit.

So my container stuff is based pretty far behind cardstack/master. How far behind?

I'm still on the `courajs/cardstack` as my `origin` remote, with `cardstack/cardstack` as my `upstream` remote. I'd like to push what I need to, and switch to just using `cardstack/cardstack` as origin, since I now have commit access.

I had a few branches on my fork, `hub` and `auth`, that I can't remember why I made them. But they're pushed to my fork, so I can explore them later to see if there's anything valuable.

The important branches I have locally are `containers` and `container-integration`. `containers` has important proof-of-concept stuff with the plugin loader and stuff, so I'd like to push that. My push was rejected though, so I'm trying to figure out why. It looks like someone rebased it? Maybe me?

Yep, because the base commit of my local `containers` branch was older than its parent commit, it must have been rebased onto it. Since no one else is using the `containers` branch, I can safely force push.

Alright, I've pushed all my important code to `cardstack/cardstack`, so I just switch it to be my `origin` remote.

Anyway, how old is my branch base? 4 weeks - `1ef2abf` Standardize on Cardstack not CardStack.

What's happened on master since then?
- Dependency updates
- `plugin-config`s now use id to specify module instead of `module` attribute
- Fix broccoli-connector causing un-killable ember-cli

What are the actual changes on our branch?
- `yarn.lock` updates
- `hub/package.json`
  - `docker-container-id`
  - `koa-proxy`
  - `nssocket`
  - `superagent` (already had transitively, but now depend on directly)
- `index.js`
  - disconnect broccoli connector
  - call out to `startHub` to start containers and get proxy middleware
- `start-hub.js` - new file
  - launch main app container & wait for `ready` message
  - send heartbeats to container
  - create proxy middleware
- `bin/server.js`
  - add --orchestrator flags
- `main.js`
  - start the orchestrator and wait on it before instantiating hub
  - listen via `nssocket` for ember-cli heartbeats
  - call `orchestrator.stop()` for `shutdown` message or missed heartbeat
- `orchestrator.js` - new file
  - create & join docker network
  - spawn elasticsearch and wait for responsiveness
  - stop elasticsearch, leave & destroy network, shutdown

So, I branched from master to start adding the feature flag seams I needed. I realized maybe I should `lerna bootstrap` to make sure stuff was all up to date. I still haven't installed lerna globally, because I don't like doing that. I was about to PR adding it to the `package.json` `scripts` entry, to allow `npm run lerna -- bootstrap`, but I remembered someone telling me about `npx`, which basically lets you use locally installed things more easily.

- https://medium.com/@maybekatz/introducing-npx-an-npm-package-runner-55f7d4bd282b

Oh wow, it's installed by default with npm 5! I didn't know you could do `npm it` to install and then run tests. Wow, you can put the output of `npx --shell-auto-fallback` into your shell profile, and it will try npx when you type a command that doesn't exist on your system. That doesn't really appeal to me, but it taught me that you can have a command not found handler in bash! New-ish in [Bash 4](http://tldp.org/LDP/abs/html/bashver4.html). Just create a function named `command_not_found_handle` and it will be called whenever a command isn't builtin or found in your path. Cool!

Anyway, I ran `npx lerna bootstrap`, and no yarn.lock diffs popped up, so we can get started.

Hmm. Feature flag for `bin/server.js` is easy, since it's a cli and you can just pass another flag. How should we handle feature flag for ember-cli? Env variable? Config file? Probably environment variable is easiest. It's temporary anyway.

### Todo:
- [x] Get basic-cardstack running with master hub (?)
- [x] Add `--containerized` flag to `bin/server.js` (just logs something though)
- [?] `makeServer` listens for ember-cli to shut down properly
- [ ] `CONTAINERIZED_HUB= ember serve` doesn't create the broccoli connector
- [ ] ember serve creates the proxy instead of instantiating the hub
- [ ] ember serve starts the `cardstack-app` container and sends the heartbeat
- [ ] hub creates network and starts elasticsearch

Alright, after forgetting and playing around with `yarn upgrade` commands, it seems like `basic-cardstack` works with newest master with no modifications. I think this is because I happened to make the id of the ephemeral plugin-config "@cardstack/ephemeral". I cleaned it up by removing the no-longer-needed `module` attribute.

Ok, to add the flag to server.js, I need a good command to run it manually. I think I have this in my notes from two weeks ago. Wow, guessed on the first try, it was [[on the 10th|September-10th,-2017]]:
```
docker run -it --rm --publish 3000:3000 --publish 6785:6785 --mount type=bind,src=/Users/aaron/dev/cardstack/packages/hub,dst=/hub/app/node_modules/@cardstack/hub --mount type=bind,src=/var/run/docker.sock,dst=/var/run/docker.sock -e CARDSTACK_SESSIONS_KEY=TK+9lwT7Xx3gwZgHRptuqfg+vB37C5HNyb+We3Cd00c= cardstack-app
```
(but the correct command has to be built into the image. I'll modify the basic-cardstack Dockerfile to use the --containerized flag instead of the ones I was using earlier)

For some reason when I get the "no living connections" error running the command above, it doesn't respond to ctrl-c. I tried running the server manually on the host, and it exits just fine, even when it's gotten that error. Maybe docker isn't correctly sending the signal? Hmm, I can add listeners for SIGINT and SIGTERM to see if/when it's getting them.

Did so, when running natively it sees a SIGINT on ctrl-c. Docker appears not to send the signal when using the run command above. Dang. I've done this entire thing before! I was missing `-it`. Pretty annoying honestly. I'll add it above so ctrl-c works correctly.

Oh well. Worth it to build the habit of always finding a good feedback cycle.

I need to continue running this natively as I go to make sure it still works correctly:
```
cd /Users/aaron/dev/basic-cardstack; CARDSTACK_SESSIONS_KEY=TK+9lwT7Xx3gwZgHRptuqfg+vB37C5HNyb+We3Cd00c= node node_modules/@cardstack/hub/bin/server.js cardstack/seeds/development -d
```
And containerized:
```
docker run -it --rm --publish 3000:3000 --publish 6785:6785 --mount type=bind,src=/Users/aaron/dev/cardstack/packages/hub,dst=/hub/app/node_modules/@cardstack/hub --mount type=bind,src=/var/run/docker.sock,dst=/var/run/docker.sock -e CARDSTACK_SESSIONS_KEY=TK+9lwT7Xx3gwZgHRptuqfg+vB37C5HNyb+We3Cd00c= cardstack-app
```

Ok, I think I pulled in the code to shut down properly based on the ember-cli heartbeat. The ember-cli code isn't written yet, but I'd like to test the first half anyway. I'll create a couple test scripts to test the 'shutdown' message and the heartbeat.
```
// test-shutdown.js
const nssocket = require('nssocket');

let hub = new nssocket.NsSocket();
hub.connect(6785);

hub.data('ready', function() {
  console.log('hub says its ready!');
  setTimeout(function() {
    console.log('telling it to shut down');
    hub.send('shutdown');
  }, 500);
});
```

```
//test-heartbeat.js
const nssocket = require('nssocket');

let hub = new nssocket.NsSocket();
hub.connect(6785);

hub.data('ready', function() {
  console.log('hub says its ready!');
  let i = 0;
  setInterval(function() {
    if (i++ < 5) {
      hub.send('heartbeat');
    } else {
      console.log('dying off...');
      process.exit(1);
    }
  }, 1000);
});
```

Both worked! Seems like a good commit to me.


# Random thoughts
- Should we always listen for ember-cli? Seems like a thing we'd disable in production. That's why I originally had these as two different cli flags. Let's just keep it as one for now though, it should be easy enough to split the ember-cli connector stuff out later.
- I read up on microtasks and promise callback scheduling the other day, after Ed mentioned it. I just started wondering whether the callback given to `new Promise()` is called synchronously or scheduled for later. A quick experiment with node shows that it is called synchronously by the constructor.
- I know environment variables don't really do true/false, they're string variables. I think I've seen `DO_THING=true` before, but it's not really necessary. I was wondering if there's a way to give an env var without needing to specify some dummy variable. Turns out you can just not put anything on the right side of the equals sign:
```
🚀 ~$ node -e "console.log(JSON.stringify(process.env.VAR));"
undefined
🚀 ~$ VAR= node -e "console.log(JSON.stringify(process.env.VAR));"
""
```
- Which npm scripts do you not have to say `run` in front of?
- The heartbeat thing should create one shutdown callback, instead of one for each listener. Then, as long as _any_ ember-cli is pinging it, it will stay up, instead of shutting down when any heartbeat drops.