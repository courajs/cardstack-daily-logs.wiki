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


# Random thoughts
- `serverMiddleware` probably shouldn't block exit
- broccoli build never yields event loop?