# Short-term goal
Have the hub listen on another port for ember-cli to connect to, and respond to a shut-down message.

# Workday notes
Alright, there are a couple tasks here:
- [ ] Add another cli switch to hub server.js
- [ ] When active, listen on another port
- [ ] Use socket.io and print out any messages on that connection
- [ ] Have ember-cli connect to that port
- [ ] Add a shut-down sequence to the hub
- [ ] trigger the shut-down in response to a shutdown message

I'm sure a few more things will fall out, let's get started.


# Random thoughts
- If the hub orchestrates its own stuff, it's gonna need to create a network, and connect itself to it. To do that, it's gonna need its own container id. Can it get that? Seems like yeah, should be possible. Maybe it's [in `/proc/self/cgroup`](https://stackoverflow.com/questions/20995351/docker-how-to-get-container-information-from-within-the-container)?