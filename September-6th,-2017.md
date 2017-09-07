## Short-term goal
`ember s` runs the hub in a container for a stock, minimal cardstack app. But we can skip code generation for now.

## Workday summary
So today I got `ember serve` successfully completing the broccoli build, and spinning up the hub docker container. Next is to figure out how we manage teardown, as well as managing other resources like the network and the elasticsearch container.

## Working notes
Ok - we just want `ember serve` to proxy requests to an already-running hub. This will require us to pull out the code generation stuff.

Hmm, `koa-proxy` is actually pretty old. The docs show outdated example code that doesn't work with the current koa version, and it uses a generators instead of async functions. I should revisit and find a better option later, but it works for now.

Ok, I've got a proxy function to return from the `serverMiddleware hook`. Thing is, we never even get there because the broccoli build hangs (as expected). Time to pull out the broccoli connector.

### Removing broccoli-connector
Oh, the server doesn't seem to stop correctly. When I ctrl-c, I get a "cleaning up..." message, but it never terminates. I don't get my shell back, and spamming ctrl-c doesn't do anything. I'll tag it and debug later, because I'd like to know what's up with that. I tagged both the basic app and the hub with a `server-hangs` tag, so I can revisit later.

I noticed `postBuild` and `buildError` hooks trying to talk to the broccoli connector. Maybe some hook like that is failing, because we're not really starting the server so the connector has nothing to connect to?

The problem is the broccoli connector. This code never returns:
```js
return new Funnel(this._broccoliConnector.tree, {
  srcDir: defaultBranch,
  destDir: 'cardstack'
});
```

Digging into the broccoli connector, I see that I need to learn a bit more about broccoli, broccoli-funnel, broccoli-plugin.

This [`quick-temp`](https://github.com/joliss/node-quick-temp) API seems a little funky to me. Why do you pass a prop name, and it assigns it onto the object you pass? Why can't the function just return a string that you assign yourself? That seems a little simpler to me. Oh well.

I mean I can probably just comment out this `treeForVendor` hook, I don't have to go in and learn it all. I want to though! Eh, I'll stay on task. I have to come back and fix it later anyway.

Ok, commenting it out I got a giant error:
```
Warning: ignoring input sourcemap for vendor/ember/ember.debug.js because ENOENT: no such file or directory, open '/Users/aaron/dev/basic-cardstack/tmp/source_map_concat-input_base_path-2Z5QVQmI.tmp/vendor/ember/ember.debug.map'
The Broccoli Plugin: [BroccoliMergeTrees: TreeMerger (vendor & appJS)] failed with:
Error: ENOENT: no such file or directory, open '/Users/aaron/dev/basic-cardstack/tmp/source_map_concat-input_base_path-2Z5QVQmI.tmp/vendor/cardstack/generated.js'
    at Object.fs.openSync (fs.js:584:18)
    at Object.fs.readFileSync (fs.js:491:33)
    at SourceMap.addFile (/Users/aaron/dev/basic-cardstack/node_modules/fast-sourcemap-concat/lib/source-map.js:75:31)
    at /Users/aaron/dev/basic-cardstack/node_modules/broccoli-concat/concat.js:200:16
    at Array.forEach (native)
    at Concat.<anonymous> (/Users/aaron/dev/basic-cardstack/node_modules/broccoli-concat/concat.js:198:24)
    at /Users/aaron/dev/basic-cardstack/node_modules/fast-sourcemap-concat/lib/source-map.js:419:12
    at initializePromise (/Users/aaron/dev/basic-cardstack/node_modules/rsvp/dist/rsvp.js:567:5)
    at new Promise (/Users/aaron/dev/basic-cardstack/node_modules/rsvp/dist/rsvp.js:1039:33)
    at SourceMap.end (/Users/aaron/dev/basic-cardstack/node_modules/fast-sourcemap-concat/lib/source-map.js:406:10)
    at Concat._doLegacyBuild (/Users/aaron/dev/basic-cardstack/node_modules/broccoli-concat/concat.js:183:22)
    at Concat.build (/Users/aaron/dev/basic-cardstack/node_modules/broccoli-concat/concat.js:106:17)
    at /Users/aaron/dev/basic-cardstack/node_modules/broccoli-plugin/read_compat.js:93:34
    at tryCatch (/Users/aaron/dev/basic-cardstack/node_modules/rsvp/dist/rsvp.js:525:12)
    at invokeCallback (/Users/aaron/dev/basic-cardstack/node_modules/rsvp/dist/rsvp.js:538:13)
    at publish (/Users/aaron/dev/basic-cardstack/node_modules/rsvp/dist/rsvp.js:508:7)

The broccoli plugin was instantiated at:
    at BroccoliMergeTrees.Plugin (/Users/aaron/dev/basic-cardstack/node_modules/broccoli-plugin/index.js:7:31)
    at new BroccoliMergeTrees (/Users/aaron/dev/basic-cardstack/node_modules/ember-cli/node_modules/broccoli-merge-trees/index.js:16:10)
    at Function.BroccoliMergeTrees [as _upstreamMergeTrees] (/Users/aaron/dev/basic-cardstack/node_modules/ember-cli/node_modules/broccoli-merge-trees/index.js:10:53)
    at mergeTrees (/Users/aaron/dev/basic-cardstack/node_modules/ember-cli/lib/broccoli/merge-trees.js:85:33)
    at EmberApp._mergeTrees (/Users/aaron/dev/basic-cardstack/node_modules/ember-cli/lib/broccoli/ember-app.js:1832:12)
    at EmberApp.javascript (/Users/aaron/dev/basic-cardstack/node_modules/ember-cli/lib/broccoli/ember-app.js:1307:17)
    at EmberApp.toArray (/Users/aaron/dev/basic-cardstack/node_modules/ember-cli/lib/broccoli/ember-app.js:1689:12)
    at EmberApp.toTree (/Users/aaron/dev/basic-cardstack/node_modules/ember-cli/lib/broccoli/ember-app.js:1711:38)
    at module.exports (/Users/aaron/dev/basic-cardstack/ember-cli-build.js:24:14)
    at Builder.setupBroccoliBuilder (/Users/aaron/dev/basic-cardstack/node_modules/ember-cli/lib/models/builder.js:56:19)
    at new Builder (/Users/aaron/dev/basic-cardstack/node_modules/ember-cli/lib/models/builder.js:30:10)
    at ServeTask.run (/Users/aaron/dev/basic-cardstack/node_modules/ember-cli/lib/tasks/serve.js:24:55)
    at Promise.resolve.then (/Users/aaron/dev/basic-cardstack/node_modules/ember-cli/lib/models/command.js:243:46)
    at tryCatch (/Users/aaron/dev/basic-cardstack/node_modules/rsvp/dist/rsvp.js:525:12)
    at invokeCallback (/Users/aaron/dev/basic-cardstack/node_modules/rsvp/dist/rsvp.js:538:13)
    at /Users/aaron/dev/basic-cardstack/node_modules/rsvp/dist/rsvp.js:606:14
```

Ah, this happens because the `included` hook is also importing the vendor file that was supposed to be generated via `treeForVendor` [here](https://github.com/cardstack/cardstack/blob/ca8e3fff358c023ffc2091db172194b9816a0a0c/packages/hub/index.js#L39).

Removed that, and it all works now :) Should I more thoroughly remove the connector, and clean up? I'm thinking no, because I'd have to go back and add a lot of that synchronization logic and stuff back anyway.

We successfully proxy through to an already-running hub instance. Now, let's start the hub ourselves.

### Actually starting the hub via `ember s`
Just a simple `spawn` of docker run starts it no problem. Now I should decide how to stop it, whether to run detached, etc.



### Running hub manually
- `docker build -t cardstack-app .`
- `docker run --rm -d --network other --network-alias elasticsearch cardstack/elasticsearch`
- `docker run --rm -d --network other --publish 3000:3000 -e CARDSTACK_SESSIONS_KEY=D8fAVnWhfkhGCQMGPs6iwewA4uJxFvuUzmZIGXuvFs= cardstack-app`


## Random thoughts
- I was wondering last night about the nature of using `docker run` without detaching. I know the `docker` cli is actually just a client which talks to the daemon. So it actually would seem kinda weird if the running container was tied to the cli process. Maybe it actually just traps your ctrl-c, and forwards a termination signal to the agent? I think we can test this by doing an attached run, force killing the cli process, and seeing if the container continues running. Yup. `docker run nginx`, then `kill -9` that process's pid, and the container is still running.
- Don't forget to swap out `koa-proxy` for something more recent
- What happens if you `await` a non-promise? Works just fine, as if you wrapped it in a Promise.resolve()