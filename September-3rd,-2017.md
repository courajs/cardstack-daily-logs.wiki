## Goal
`ember s` runs the hub in a container for a stock, minimal cardstack app. But we can skip code generation for now.

## Workday summary
I reconsidered using images instead of containers and volumes for a lot of this state. The main realization is that we don't actually really need to bind-mount our code directory in they hub's container, because node & koa don't hotload code anyway - this is the hub, not ember-cli.
The initial Dockerfile I made for the app seems like it will work well. I feel pretty good about just having an ember-cli generator for the Dockerfile (eventually).
I worked three 20-minute sessions.

## Working notes
Ok. For the hub to actually run in a container, it needs a few things.
- Project directory mounted
  - why?
    - needs package.json to start crawling dependencies
    - to load project-local features
    - your seeds are in there somewhere
- Project deps installed
  - needs to actually run plugin code, and hub itself
- pass in encryption key
- pass in seed path

Question - can we leverage image layers for the yarn installs? It would give us caching of the installs, but let us create symlinks on top.
Well, we want to bind-mount the whole project directory in.
Actually, what's even the point of bind-mounting in?
- Ember stuff is served by ember-cli, not hub.
- Changes to local features/seeds/node code are gonna require restarting the server anyway. Could just copy new files into image and run new container.
- But am I changing strategies too often?
- What would be the impact on the git data source? `.git` would no longer be bound, meaning writes would no longer persist to the host. Good? Bad? We'd need to add some mechanism for specifying binds in development? Or `@cardstack/git` would just need to specify a persistence volume? Maybe that.

## Image-based strategy
Do I need the VOLUME Dockerfile instruction here? Nah, don't think so. Want it for other stuff (contenta)
So, do we have to generate a Dockerfile on disk?
Let's dig into the `docker build` command, to see about this.
Yeah, I really think we do have to put it on disk, within the project folder.
- we could put it into the user's project and check it in, maybe with an `ember generate`?
- we could generate it in a temporary dir

- How's this shit gonna interact with symlinks and stuff?
  - We just generate a different Dockerfile, right? One with commands to do symlinking and stuff.

`ember s` on a clean machine:
- generate a Dockerfile if necessary (and `.dockerignore`)
  - [x] manually via filesystem
  - [ ] manually via cli generator
  - [ ] automatically
- build the image if necessary
  - [ ] manually
  - [ ] automatically
- start a container



## Random thoughts
- maybe we can use a build container + FROM to leverage yarn cache better?
- In [Dockerfile Best Practices](https://docs.docker.com/engine/userguide/eng-image/dockerfile_best-practices/#avoid-installing-unnecessary-packages), they suggest not installing unneccessary packages, like text editors. Can you mount the entire filesystem of one container into another? This would let you have minimal containers & images, but dive in and inspect them using the tools and programs of a full-featured "dev" or "debugging" image.
- How does the VOLUME Dockerfile instruction work? Are these different from the ones I've been using? Do they show up with `docker volume ls`? Do some manual investigation. https://stackoverflow.com/questions/28510982/dockerfile-understanding-volume-instruction