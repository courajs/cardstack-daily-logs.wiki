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