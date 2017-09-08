## Short-term goal
`ember s` spins up an elasticsearch container, a hub container, and a network for them to communicate on, and tears them down on exit.

## Workday summary
So I dove into the problem of properly starting and stopping the hub during `ember serve`.

It's pretty easy to start, but stopping it reliably is a lot more difficult. There's no existing hook to do cleanup, and node's `process.on('exit')` doesn't fire in response to `SIGINT` from a user's ctrl-c. We can likely make use of [some private ember-cli code](https://github.com/ember-cli/ember-cli/blob/f46be84f38a0c790f864d5b982e675c206f59a45/lib/utilities/will-interrupt-process.js#L79) to handle most exit cases, but the worst cases of `SIGKILL`, force quit, etc. would still all be unhandled. 

The basic reason we want to handle all this cleanly is developer experience & trust. If we leave garbage sitting around on their system, they'll start to think CardStack is unreliable. And big picture, we're trying to get a huge number of developers to jump onto CardStack as a platform.

Anyway, Ed suggested we could give the hub a heartbeat mode, where it listens for a keepalive signal from the parent ember-cli process. We already need a communication channel for messages about ember-cli builds and code generation, so this should actually fit pretty naturally. We want some simple-to-use bi-directional communication channel. I think some nice abstraction (like socket.io) over a simple tcp connection should work nicely.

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

I did a little reading about k8, and rkt. I forgot to take notes, since I'm a little new to this constant notes thing. I'm gonna go back and do the same reading again and take notes, but I'm putting that off till tomorrow.

In the meantime though, we are gonna need some kinda orchestrator thing. Although we might end up using kubernetes or similar to get into the desired state, we still need logic to crawl plugins and plugin-configs and stuff to figure out what things we actually need running, and that communication channel. I do feel like working on that tonight, so I'll get started.

### Orchestrator and stuff
So, what are the communication requirements between ember-cli and containers?
- The initial broccoli build needs to wait until the hub is up and running (container should tell ember-cli when it's ready)
- The broccoli build needs to fetch generated code from the hub
- When certain data or schema is modified, the hub needs to trigger a re-build in ember-cli
- When ember-cli is shutting down, it should send a tear-down request to container
- ember-cli should send a heartbeat to container

Only the first three exist in the current implementation. How do they work?

How does the broccoli builder know the hub is initialized? This is a bit complicated. But basically we create a "connector" with a broccoli node. We pass the node (wrapped in a Funnel) to ember-cli. ember-cli tells that node to build, which is async. The build first awaits a promise which was generated on init, with the resolver stored on the connector. So, the build is waiting for that resolver to be called. When we start the hub up, we pass in the resolver. The hub instantiates the code generators, and any dependencies, then calls the resolver with the code generators. Now, the broccoli node moves on to actually calling the code generators, which may also be async. They can request data or schema from the hub, which won't resolve till it's all spun up and ready. Finally, the node takes the output of the code generation and finishes the build.

How does broccoli fetch generated code from the hub? It's handed instances of the code generators, calls their `generateCode` method, and gets a string.

How does the hub cause a broccoli rebuild?
The method is there in preparation, but it never actually does it.

How should we do these in a containerized world?
Main options:
  - sockets/pipes
  - unix signals
    - seems pretty limited. There's SIGUSR1 and SIGUSR2, but node reserves SIGUSR1, and it seems a bit awkward
    - actually, since containers are running in the docker vm, we can't send them signals directly, we go through the docker client. That's fine, but it means the containers actually can't send signals to the ember-cli process

I think we really want some sort of bi-directional message-passing channel.

- The initial broccoli build needs to wait until the hub is up and running (container should notify ember-cli when it's ready)
- The broccoli build needs to fetch generated code from the hub
  - http call to the generated code endpoint (socket, piggybacked)
- When certain data or schema is modified, the hub needs to trigger a re-build in ember-cli
- When ember-cli is shutting down, it should send a tear-down request to container
- ember-cli should send a heartbeat to container



### Running hub manually
- `docker build -t cardstack-app .`
- `docker run --rm -d --network other --network-alias elasticsearch cardstack/elasticsearch`
- `docker run --rm -d --network other --publish 3000:3000 -e CARDSTACK_SESSIONS_KEY=D8fAVnWhfkhGCQMGPs6iwewA4uJxFvuUzmZIGXuvFs= cardstack-app`


## Random thoughts