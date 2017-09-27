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
- Hub attaches itself to network dynamically. Someday, there could be a network for each branch, and we can connect to each one dynamically!
- !! We can build the image from inside a container. `ember hub:build` could do `docker run cardstack/build` or something.
- yarn linking
  - It's probably fine to crawl on the host, since they're doing node development
  - Or we could make them specify the highest-level dir that contains all their linked modules
- We'll need to bind in-repo addons
  - Should be easy to add to basic-cardstack
  - We will require in-repo addons to specify their deps properly


## Todo list

- [ ] hub:start/stop commands
- [ ] Docker as the only startup dependency



# Random thoughts
- `serverMiddleware` probably shouldn't block exit
- broccoli build never yields event loop?
- js async generators