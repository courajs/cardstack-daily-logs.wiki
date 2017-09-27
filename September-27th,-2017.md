# Today's goal
Actually hook up the code generation

# Workday notes
I have to clean up the persisting services stuff I did yesterday on stream. Basically we're instantiating an Orchestrator with some config now.

## PR Review
- Separate subdir for ember-cli code (have to set `main` key in package.json, then can move ember)
- What are all the boundaries of things people will want to do manually?
  - `ember hub:start`
  - `ember hub:stop`
  - `ember hub:build`
- containerizing ember-cli. To getstarted:
  - node
  - yarn
  - ember-cli
  - docker
- Let's get that down to just docker.
- We want to not use `serverMiddleware` to proxy
- Start cross-origin
- start SSL somehow?
  - Tom Dale had libraries that knew how to set up self-signed certs to be trusted
- Maybe broccoli blocking the loop caused the heartbeat issues yesterday?
- Why `treeForVendor` for codegen?
  - app gets merged into app namespace
  - addon, not found by the resolver, but it's namespaced under your packageName
  - vendor, less processing. Doesn't do transpiling or anything. Can do your own AMD module names. Can do some in app namespace, some external.
  - We will probably want to split into app/addon trees eventually.




# Random thoughts
- `serverMiddleware` probably shouldn't block exit
- broccoli build never yields event loop?
- js async generators
