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
- add flags to `bin/server.js`
- `index.js`
  - disconnect broccoli connector
  - call out to `startHub` to start containers and get proxy middleware
- `start-hub.js` - new file
  - launch main app container & wait for `ready` message
  - send heartbeats to container
  - create proxy middleware
- `main.js`
  - start the orchestrator and wait on it before instantiating hub
  - listen via `nssocket` for ember-cli heartbeats
  - call `orchestrator.stop()` for `shutdown` message or missed heartbeat
- `orchestrator.js` - new file
  - create & join docker network
  - spawn elasticsearch and wait for responsiveness
  - stop elasticsearch, leave & destroy network, shutdown
