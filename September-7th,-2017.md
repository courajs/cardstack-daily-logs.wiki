## Short-term goal
`ember s` spins up an elasticsearch container, a hub container, and a network for them to communicate on, and tears them down on exit.

## Workday summary
## Working notes
### Actually starting the hub via `ember s`
Just a simple `spawn` of docker run starts it no problem. Now I should decide how to stop it, whether to run detached, etc.

Ok, so I'm just going to experiment with spawning processes in the `process.on('exit')` hook.

Maybe it's fine to use `spawnSync` and friends here? We do actually want to make sure we clean up fully when we exit, right?

Hmmmm, seems like the process exit event doesn't fire when you ctrl-c! How do we handle this well?

I guess I always see that `cleaning up...` message when I exit ember-cli. Maybe there's a hook? Doesn't seem like there's one in [the addon hooks](https://ember-cli.com/api/classes/Addon.html). I guess I'll dig into ember-cli code and see where that message comes from. It's [here](https://github.com/ember-cli/ember-cli/blob/bcd012894c50678830b518c2599901165f93d53b/lib/models/builder.js#L189). It's the cleanup for the broccoli build though, doesn't seem like the right place for our cleanup.

Hmm, no answer here that's obvious to me. I guess I'll look into listening for the SIGINT signal? Supposedly that doesn't work on Windows though :/

Actually, that may be old information. I think ctrl-c on Windows may be sort of manually mapped to a SIGINT event: https://github.com/nodejs/node-v0.x-archive/issues/1553

Hmm, I had a bit of a random idea. I'm not sure if it's feasible, since I'm a little fuzzy on OS process mechanics. Can we spawn a new watcher process, that just waits for the ember-cli process to exit? And then when it does, it stops the containers?

I think I need to read up more on how processes work, parent/child, waiting on processes, etc.

What is a process group? (mentioned in [the `child_process` docs](https://nodejs.org/api/child_process.html#child_process_options_detached))

Actually, first, I found something interesting in ember-cli startup about capturing process.exit and the like: https://github.com/ember-cli/ember-cli/blob/master/lib/cli/index.js#L70

Well, whatever trigger mechanism we use for the cleanup, it's gonna be about the same process. Let's write the cleanup process and trigger it manually.



### Running hub manually
- `docker build -t cardstack-app .`
- `docker run --rm -d --network other --network-alias elasticsearch cardstack/elasticsearch`
- `docker run --rm -d --network other --publish 3000:3000 -e CARDSTACK_SESSIONS_KEY=D8fAVnWhfkhGCQMGPs6iwewA4uJxFvuUzmZIGXuvFs= cardstack-app`


## Random thoughts