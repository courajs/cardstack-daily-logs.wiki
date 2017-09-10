# Short-term goal
Add a switch to `bin/server.js` which listens on a port and establishes a communication channel with ember-cli.

# Workday notes
This involves adding support for a `--ember-connector` flag to `bin/server.js`, and passing that as an option to `makeServer()` in `main.js`.

Alright, so I made a listener in the hub. It's a hello world, listening for a `hello` message, and logging "WELL, HI!!" to the console in response. Now I bump into needing to get local hub stuff into the container. Until now, I only needed custom stuff being run by ember-cli, on the host. Now I need custom stuff inside the container, so the simple Dockerfile that runs `npm install` doesn't work. I guess there's the simple solution of just publishing to the registry. Maybe I should just do that for now? It's on the todo list to solve the complex linking case anyway. Oh, actually, I should just be able to bind-mount where I launch the container, right? Let's try that.

Nice, bind-mount worked great. I got simple communication between ember-cli and the hub!

Ok, so now I have to start adding some startup/shutdown features to the hub. I think I'll add a `-o`/`--orchestrator` flag which causes it to start the elasticsearch container, and later create the network and stuff.

- [ ] add `-o` flag
- [ ] with orchestrator flag, start the elasticsearch container
- [ ] add shutdown routine, stops elasticsearch
- [ ] run shutdown in response to shutdown message on socket

Don't really need to run `ember serve` to test this stuff. Here's the manual command:
```
docker run --rm --label com.cardstack --network other --publish 3000:3000 --publish 6785:6785 --mount type=bind,src=/Users/aaron/dev/cardstack/packages/hub,dst=/hub/app/node_modules/@cardstack/hub --mount type=bind,src=/var/run/docker.sock,dst=/var/run/docker.sock -e CARDSTACK_SESSIONS_KEY=TK+9lwT7Xx3gwZgHRptuqfg+vB37C5HNyb+We3Cd00c= cardstack-app
```

I don't really want to deal with figuring out how to reliably see if elasticsearch has come up fully, so I just wanted to know how fast it comes up.
Starting up the cardstack/elasticsearch container took about 22 seconds, checked using this command:
```
docker run -d --rm --publish 9200:9200 cardstack/elasticsearch; date; while ! curl http://localhost:9200; do echo hey; sleep 1; done; date
```
So, I'm just gonna use a 30 second timeout for now to wait until I expect the server to be up.

I was hoping we could create a network with no name, and just get the random id back. But, the name is a required parameter for creating the network. I guess we'll just generate one based on the name of the app. We could always just generate random names for ourselves in the future, if avoiding collisions like that is ever important in the future.

Ok, I'm creating the network, and running the elasticsearch container on that network. Now this orchestration container just needs to attach itself to the network so that it can communicate with the elasticsearch container.

For that we need to somehow introspect our container id. I looked briefly into this the other day, it should be doable.