## Short-term goal
`ember s` runs the hub in a container for a stock, minimal cardstack app. But we can skip code generation for now.

## Workday summary
Not a lot of progress today. I just dug into some docker capabilities, and hub/index.js. I added some simple proxy middleware to forward requests to the hub, but `ember serve` isn't working yet.

## Working notes
Ok. We have the hub running in a container, talking to elasticsearch, functioning normally.
Now we need to tie it together to run automatically via `ember serve`.
A couple questions:
- should we generate a Dockerfile inside the project, or just pass it to `docker build` via STDIN?
  - I'm leaning stdin. It's one less thing for the user to deal with. It means one less step to upgrades (ones which change the image structure). But maybe that step to upgrades is actually beneficial? Like the diffs you get for ember-cli-build.js and stuff.
- How should we create & destroy the docker network necessary for the es/hub communication?

### Running hub manually
- `docker build -t cardstack-app .`
- `docker run --rm -d --network other --network-alias elasticsearch cardstack/elasticsearch`
- `docker run --rm -d --network other --publish 3000:3000 -e CARDSTACK_SESSIONS_KEY=D8fAVnWhfkhGCQMGPs6iwewA4uJxFvuUzmZIGXuvFs= cardstack-app`


### `ember serve`
- [ ] build docker image
  - [ ] with existing Dockerfile
  - [ ] via stdin
- [ ] create network
- [ ] start elasticsearch
- [ ] start hub
- [?] proxy to hub
- [ ] disconnect broccoli
- [ ] clean up properly

Can we pass custom ignore rules via `docker build` command? We want to if we use stdin for the Dockerfile. Doesn't seem so 😞 This means we have to add a `.dockerignore` file to their disk? Or like manually filter into a .tar ourselves, and pipe that into `docker build` blech.
Can we just not use `.dockerignore`. It will be slower, but maybe that's better than adding complexity?
Unfortunately, this means it sends it every time. So `docker build` won't just instantly realize it can use the cache, it has to tar and send the whole directory, including node_modules. This also ends up copying the node_modules into the image. :(

How do we shut down the server?
I guess we can just not detach the container? Then, it will be a child process, and will be killed when the server stops.

Where should we start the server? Still in `serverMiddleware`? Optionally we can not even use serverMiddleware, and just point the UI at the hub port instead of the ember-cli port. That prevents us from needing to set up proxy middleware to the hub port. But it steps us outside of the ember-cli way of doing things a little.
When/how many times does included run? Only once?

Huh. There's this global co-ordination stuff.
Build hooks can't resolve until hub does its first codegen build.
`serverMiddleware` doesn't run until after that?
Included seems to run once(ish). The broccoli tree is only created once, although subtrees may invalidate and re-run, the actual broccoli tree instances are only created once. That's why you have to re-start the server when you add & remove deps. But, included may run multiple times if the same plugin is specified by multiple modules. It might be the same function from the same code file if the dep got hoisted, or completely different versions. I guess we still want to do all that.

We talked about maybe sidestepping the `serverMiddleware` hook and having the ember app talk directly to the hub host & port - but for now I'm just going to return some proxy middleware from the hook. I found the lovely-looking [`koa-proxy`](https://github.com/popomore/koa-proxy) package.


## Random thoughts
- What do I have to do about `ELASTICSEARCH_PREFIX`?