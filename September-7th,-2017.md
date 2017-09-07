## Short-term goal
`ember s` spins up an elasticsearch container, a hub container, and a network for them to communicate on, and tears them down on exit.

## Workday summary
## Working notes
### Actually starting the hub via `ember s`
Just a simple `spawn` of docker run starts it no problem. Now I should decide how to stop it, whether to run detached, etc.



### Running hub manually
- `docker build -t cardstack-app .`
- `docker run --rm -d --network other --network-alias elasticsearch cardstack/elasticsearch`
- `docker run --rm -d --network other --publish 3000:3000 -e CARDSTACK_SESSIONS_KEY=D8fAVnWhfkhGCQMGPs6iwewA4uJxFvuUzmZIGXuvFs= cardstack-app`


## Random thoughts
