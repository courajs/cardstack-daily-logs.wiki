## Short-term goal
`ember s` spins up an elasticsearch container, a hub container, and a network for them to communicate on, and tears them down on exit.

## Workday summary
## Working notes
### Actually starting the hub via `ember s`
Just a simple `spawn` of docker run starts it no problem. Now I should decide how to stop it, whether to run detached, etc.

Ok, so I'm just going to experiment with spawning processes in the `process.on('exit')` hook.

Maybe it's fine to use `spawnSync` and friends here? We do actually want to make sure we clean up fully when we exit, right?

Hmmmm, seems like the process exit event doesn't fire when you ctrl-c! How do we handle this well?

I guess I always see that `cleaning up...` message when I exit ember-cli. Maybe there's a hook? Doesn't seem like there's one in [the addon hooks](https://ember-cli.com/api/classes/Addon.html). I guess I'll dig into ember-cli code and see where that message comes from.



### Running hub manually
- `docker build -t cardstack-app .`
- `docker run --rm -d --network other --network-alias elasticsearch cardstack/elasticsearch`
- `docker run --rm -d --network other --publish 3000:3000 -e CARDSTACK_SESSIONS_KEY=D8fAVnWhfkhGCQMGPs6iwewA4uJxFvuUzmZIGXuvFs= cardstack-app`


## Random thoughts