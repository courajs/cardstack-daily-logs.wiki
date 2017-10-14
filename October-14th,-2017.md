# Today's goal
Finishing hub:start and hub:stop. This requires buffing up the ember/hub communication channel

# Workday notes
We need to turn the heartbeat feature off by default, so that the hub doesn't shut itself down immediately after hub:start.

Maybe on the hub side it should be an EmberConnectionServer instead of EmberConnection

We want a way for ember-cli connecting to a hub to be able to query whether it's up/serving requests, rather than just waiting for a ready message. Maybe `subscribeReady`?

Ok, set up the ember-cli commands, feels pretty good to have them!

Moving onto codegen. Simply starting the hub and curling /codegen/master, I get an error:
```
Sat, 14 Oct 2017 19:58:45 GMT cardstack/server start GET /codegen/master

  TypeError: Cannot read property 'modulePrefix' of undefined
      at CodeGenerators.generateCodeForBranch (/hub/packages/@cardstack/hub/code-generators.js:20:50)
      at <anonymous>
      at process._tickCallback (internal/process/next_tick.js:188:7)
```

This is because the hub is no longer getting the ember config. That was originally done in [`index.js`](https://github.com/cardstack/cardstack/blob/c1f073996bed69a74c8064324ed6366631a49d0c/packages/hub/index.js#L207). Now we have to do this either inside the container, or pass it in. I'm thinking we do it inside the container, by making sure to pass in the environment. Then it can get it itself? The only thing is, it's a method on the ember-cli project to get the config path (`this.project.configPath()`). How do we get this inside the container? I'm gonna check the source of that method. (There's also the `config()` method)

Well, `configPath` takes into account that addons can specify their own config path in `package.json`. And `config()` merges app config with addon config. Do we care about all that? What are we using the config for? It seems at the moment we only use it for `modulePrefix` in codegen.

In that case we can just use app config, and we can manually require it from `config/environment.js`.