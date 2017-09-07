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

### Ed call
Maybe the Dockerfile COPY can just copy everything except node_modules?

We can put the .dockerignore in the default generator?

Actually, we really only need a few things - the package.json, cardstack folder, in-repo addons

Start of admin gui, geo field editor.
Breaking change - plugin configs no longer have the module prop, just use id.
A searcher for feature resources.
Moving implicit dependencies like field type & plugin config to real jsonapi relationships

ember-cli
weird stuff goes on during exit.
Some output doesn't get flushed on exit.
Debugging in VSCode helps a lot.
Cleanup stuff waits for broccoli to exit.
On master, we make sure broccoli always exits.
To shut down docker containers and stuff, we could use the same capture exit thing?
In ember-cli's util folders, it has functions for adding exit handlers
`willInterruptProcess`
`addHandler`, `removeHandler`, `teardown`
ember-cli is a peer dependency, you don't need a direct dep.
We could do something someday with a heartbeat into the docker container, to shut itself down if ember-cli gets `kill -9` or something
Kubernetes! fate-sharing might be useful - if X dies, take me down too.


### Kubernetes
Ed raised the idea of having an orchestrator that will clean itself up. We can send it a signal, or maybe a message over whatever communication channel the broccoli connector is using to trigger a shutdown & cleanup, or it can be in heartbeat mode where after some timeout it will decide the parent process has terminated and will automatically shut down and clean up.

So, I'm gonna dig into kubernetes a bit to see if we can run this in the container, what the capabilities are like, what it would be like to use it, etc. Let's check out [the tutorial](https://kubernetes.io/docs/tutorials/kubernetes-basics/).

Ok - bunch of interesting stuff here.

I did a little reading about k8, and rkt. I forgot to take notes, since I'm a little new to this constant notes thing.



### Running hub manually
- `docker build -t cardstack-app .`
- `docker run --rm -d --network other --network-alias elasticsearch cardstack/elasticsearch`
- `docker run --rm -d --network other --publish 3000:3000 -e CARDSTACK_SESSIONS_KEY=D8fAVnWhfkhGCQMGPs6iwewA4uJxFvuUzmZIGXuvFs= cardstack-app`


## Random thoughts