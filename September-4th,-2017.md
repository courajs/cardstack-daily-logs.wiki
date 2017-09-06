## Goal
`ember s` runs the hub in a container for a stock, minimal cardstack app. But we can skip code generation for now.

## Workday summary
I've arrived once again at having the hub running inside a container. But this time we're embedding a lot more state in the image. Only dynamic stuff happening is network, to connect with elasticsearch and eventually other services, and the encryption key.

It's all run manually right now. The next step is to tie it all together via `ember serve`, but I have a few questions to answer first.
- should we generate a Dockerfile inside the project, or just pass it to `docker build` via STDIN?
- How should we create & destroy the docker network necessary for the es/hub communication?

I worked 4 20-minute sessions, and some extra time here at the end reading up on docker network capabilities.

## Working notes
Ok. For the hub to actually run in a container, it needs a few things.
- Project code
- Project deps installed
- encryption key
- seed path

How do we shut down the server?
I guess we can just not detach the container? Then, it will be a child process, and will be killed when the server stops.

Where should we start the server? Still in `serverMiddleware`? Optionally we can not even use serverMiddleware, and just point the UI at the hub port instead of the ember-cli port. That prevents us from needing to set up proxy middleware to the hub port. But it steps us outside of the ember-cli way of doing things a little.

Not baking in encryption secret.
Baking in elasticsearch url.
Baking in seed path in CMD

Next is to hook the server up with an elasticsearch instance. Via network, right?
- Does the elasticsearch image work now/still? Seems to work ok.
- Is the elasticsearch image magically persistent somehow? nope. Maybe you can easily use a volume though
- [x] create network manually
- should we bake ELASTICSEARCH url env value into image? Yeah, that's a lot nicer.
- where should we create the network? One-off each time for the server run? Dunno for sure. There's no magic --rm or anything.


`ember s` on a clean machine:
- generate a Dockerfile if necessary (and `.dockerignore`)
  - [x] manually via filesystem (in basic-cardstack repo)
  - [ ] via cli generator
         OR
  - [ ] via stdin
  - [ ] automatically
- build the image if necessary
  - [x] manually (docker build .)
  - [ ] automatically
- run elasticsearch in a container
  - [x] manually `docker run --rm --network other --network-alias elasticsearch cardstack/elasticsearch`
- run hub in a container
  - [x] manually !!
  - [ ] with `ember s`
Running hub manually
- `docker run --rm -d --network other --network-alias elasticsearch cardstack/elasticsearch`
- `docker run --rm -itP --network other -e CARDSTACK_SESSIONS_KEY=D8fAVnWhfkhGCQMGPs6iwewA4uJxFvuUzmZIGXuvFs= cardstack-app`



## Random thoughts
- `docker run -e CARDSTACK_SESSIONS_KEY=D8fAVnWhfkhGCQMGPs6iwewA4uJxFvuUzmZI+GXuvFs= cardstack-app` doesn't respect ctrl-c. Do I just need a -t flag for docker run or something? Yes. Needs -it. -i only doesn't do anything, -t only detaches the container, but it keeps running in the background. Only for the hub though ?!? `docker run cardstack/elasticsearch` terminates just fine without.
- Should we generate a Dockerfile on disk or use stdin?
  - If we generate it, should we recommend ignoring it or checking it in?
- How are linked modules gonna work?
- The default 10 page size always throws me, I think my seeds aren't loaded or something



# Random thoughts to revisit
- maybe we can use a build container + FROM to leverage yarn cache better?
- In [Dockerfile Best Practices](https://docs.docker.com/engine/userguide/eng-image/dockerfile_best-practices/#avoid-installing-unnecessary-packages), they suggest not installing unneccessary packages, like text editors. Can you mount the entire filesystem of one container into another? This would let you have minimal containers & images, but dive in and inspect them using the tools and programs of a full-featured "dev" or "debugging" image.
- How does the VOLUME Dockerfile instruction work? Are these different from the ones I've been using? Do they show up with `docker volume ls`? Can I use this for contenta db stuff? Do some manual investigation. https://stackoverflow.com/questions/28510982/dockerfile-understanding-volume-instruction
- Impact of image strat on the git data source? `.git` would no longer be bound, meaning writes would no longer persist to the host. Good? Bad? We'd need to add some mechanism for specifying binds in development? Or `@cardstack/git` would just need to specify a persistence volume? Maybe that.
