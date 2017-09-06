## Short-term goal
`ember s` runs the hub in a container for a stock, minimal cardstack app. But we can skip code generation for now.

## Workday summary

## Working notes
Ok - we just want `ember serve` to proxy requests to an already-running hub. This will require us to pull out the code generation stuff.

Hmm, `koa-proxy` is actually pretty old. The docs show outdated example code that doesn't work with the current koa version, and it uses a generators instead of async functions. I should revisit and find a better option later, but it works for now.

Ok, I've got a proxy function to return from the `serverMiddleware hook`. Thing is, we never even get there because the broccoli build hangs (as expected). Time to pull out the broccoli connector.

Oh, the server doesn't seem to stop correctly. When I ctrl-c, I get a "cleaning up..." message, but it never terminates. I don't get my shell back, and spamming ctrl-c doesn't do anything. I'll tag it and debug later, because I'd like to know what's up with that. I tagged both the basic app and the hub with a `server-hangs` tag, so I can revisit later.

I noticed `postBuild` and `buildError` hooks trying to talk to the broccoli connector. Maybe some hook like that is failing, because we're not really starting the server so the connector has nothing to connect to?



### Running hub manually
- `docker build -t cardstack-app .`
- `docker run --rm -d --network other --network-alias elasticsearch cardstack/elasticsearch`
- `docker run --rm -d --network other --publish 3000:3000 -e CARDSTACK_SESSIONS_KEY=D8fAVnWhfkhGCQMGPs6iwewA4uJxFvuUzmZIGXuvFs= cardstack-app`


## Random thoughts
- I was wondering last night about the nature of using `docker run` without detaching. I know the `docker` cli is actually just a client which talks to the daemon. So it actually would seem kinda weird if the running container was tied to the cli process. Maybe it actually just traps your ctrl-c, and forwards a termination signal to the agent? I think we can test this by doing an attached run, force killing the cli process, and seeing if the container continues running. Yup. `docker run nginx`, then `kill -9` that process's pid, and the container is still running.
- Don't forget to swap out `koa-proxy` for something more recent