# Short-term goal
Add a switch to `bin/server.js` which listens on a port and establishes a communication channel with ember-cli.

# Workday notes
This involves adding support for a `--ember-connector` flag to `bin/server.js`, and passing that as an option to `makeServer()` in `main.js`.

Alright, so I made a listener in the hub. It's a hello world, listening for a `hello` message, and logging "WELL, HI!!" to the console in response. Now I bump into needing to get local hub stuff into the container. Until now, I only needed custom stuff being run by ember-cli, on the host. Now I need custom stuff inside the container, so the simple Dockerfile that runs `npm install` doesn't work. I guess there's the simple solution of just publishing to the registry. Maybe I should just do that for now? It's on the todo list to solve the complex linking case anyway. Oh, actually, I should just be able to bind-mount where I launch the container, right? Let's try that.

Nice, bind-mount worked great. I got simple communication between ember-cli and the hub!