# Short-term goal
Have the hub listen on another port for ember-cli to connect to, and respond to a shut-down message.

# Workday Summary
I really just investigated what would be the best communication channel between ember-cli and the hub. I settled on [`nssocket`](https://www.npmjs.com/package/nssocket), a small event-and-message-passing wrapper around tcp sockets.

# Workday notes
Alright, there are a couple tasks here:
- [ ] Add another cli switch to hub server.js
- [ ] When active, listen on another port
- [ ] Use socket.io and print out any messages on that connection
- [ ] Have ember-cli connect to that port
- [ ] Add a shut-down sequence to the hub
- [ ] trigger the shut-down in response to a shutdown message

I'm sure a few more things will fall out, let's get started.

## Socket.io
I haven't used socket.io in like 4 years, so I'm gonna go check out the API and stuff

The tutorial is browser/server focused, I don't know how awkward the support is for simple node<->node communication.

So it looks like `engine.io` is the extracted core communication stuff. Since I'm not gonna want rooms or anything, this may be the way to go.

Although, it does do websocket connection upgrade stuff. Is there a simpler thing for just talking to a tcp socket?

Maybe we should just use the node APIs? https://nodejs.org/api/net.html#net_socket_connect

Ok, after reading the `net` module docs a bit, I think a simple event system based around that should be fine.

I'm gonna take a few minutes and write a simple event channel client/server thingy.

Actually, I found this [`nssocket`](https://www.npmjs.com/package/nssocket) module that looks nice. It's not _perfect_ - the last release was 2 years ago, and the docs are a little verbose. I could also just take heavy inspiration from it and write my own. But I'm gonna try using it first, and see if I run into any issues.

## `nssocket`
It works great! The API is slightly different, but this is pretty much what I envisioned. Let's stick this into the hub.


# Random thoughts
- If the hub orchestrates its own stuff, it's gonna need to create a network, and connect itself to it. To do that, it's gonna need its own container id. Can it get that? Seems like yeah, should be possible. Maybe it's [in `/proc/self/cgroup`](https://stackoverflow.com/questions/20995351/docker-how-to-get-container-information-from-within-the-container)?