- Fork ember-cli process to get around broccoli build blocking the main thread?
- swap in `util.promisify`
- make binding to a local hub easy
- maybe [`dockerfilejs`](https://www.npmjs.com/package/dockerfilejs) for Dockerfile generation?
- global state stuff should be minimized, kept async, to allow for better decentralization later
- we can always just require plugins to provide some `ready` method
- can you make `docker run` not return until the healthcheck passes?
- loop curl call to elasticsearch (intermediate step before HEALTHCHECK)
- more explicitly mark files run on host (more backwards-compatible)
- handle missing docker images (in orchestrator)
- docker elasticsearch spawn failure
- chrome debugger port support
- audit docker labels
- yarn install --pure-lockfile vs --frozen-lockfile
- make sure to check docker version
- where can we add detection for if things have been linked/unlined,
  installed/uninstalled?
- What did I mean when I wrote this? "check if linked packages have microservices?"
- Better way than timeout of deciding elasticsearch is ready
- Mode to keep vs auto-remove containers
- Don't forget to swap out `koa-proxy` for something more recent
- What do I have to do about `ELASTICSEARCH_PREFIX`?
- How should we dockerignore node_modules correctly?
- The default 10 page size always throws me, I think my seeds aren't loaded or something
- `docker run -e CARDSTACK_SESSIONS_KEY=D8fAVnWhfkhGCQMGPs6iwewA4uJxFvuUzmZI+GXuvFs= cardstack-app` doesn't respect ctrl-c. Do I just need a -t flag for docker run or something? Yes. Needs -it. -i only doesn't do anything, -t only detaches the container, but it keeps running in the background. Only for the hub though ?!? `docker run cardstack/elasticsearch` terminates just fine without.
- What was the deal with the elasticsearch image not working? It seemed to be `cardstack/elasticsearch:dev`, but not `cardstack/elasticsearch:latest` (id `5a2224e56d65`)
- maybe we can use a build container + FROM to leverage yarn cache better?
- In [Dockerfile Best Practices](https://docs.docker.com/engine/userguide/eng-image/dockerfile_best-practices/#avoid-installing-unnecessary-packages), they suggest not installing unneccessary packages, like text editors. Can you mount the entire filesystem of one container into another? This would let you have minimal containers & images, but dive in and inspect them using the tools and programs of a full-featured "dev" or "debugging" image.
- How does the VOLUME Dockerfile instruction work? Are these different from the ones I've been using? Do they show up with `docker volume ls`? Can I use this for contenta db stuff? Do some manual investigation. https://stackoverflow.com/questions/28510982/dockerfile-understanding-volume-instruction
- Impact of image strat on the git data source? `.git` would no longer be bound, meaning writes would no longer persist to the host. Good? Bad? We'd need to add some mechanism for specifying binds in development? Or `@cardstack/git` would just need to specify a persistence volume? Maybe that.

# Maintainer love
A few projects we're relying on seem like the maintainer could use a little help cleaning up some longstanding issues. If we get to a pretty stable place and feel we want to give some time back to supporting packages, these seem like good candidates:
- [`tar-stream`](https://github.com/mafintosh/tar-stream/issues)
- [`nssocket`](https://github.com/foreverjs/nssocket/issues)