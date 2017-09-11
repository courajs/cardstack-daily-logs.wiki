# Today's goal
First, just pairing with Ed for a while. Then, finish the orchestration spin-up and teardown, and heartbeat. That will get us to `ember serve` is complete, except missing code generation.

# Pairing with Ed

# Workday notes

Ok, so we ensure the docker network exists, the elasticsearch container is attached to it. Now the orchestrator container just needs to attach itself to that network.

To do that, we need the container id. Apparently the best way to get the container id is to check `/proc/self/cgroup`. This could probably be put in its own module, `docker-container-id`.

Ok, published `docker-container-id` real quick.

Alright! Using that module, it's pretty easy for the orchestrator to add itself to the `cardstack-network` network, and get hostname resolution for other containers on the network.

Now, let's flesh out the create/teardown process for the network, elasticsearch, etc.

As I'm creating these containers, I'm wondering whether I should specify `--rm` or not. Without, it will kind of junk up the user's system. But debugging might be a lot harder if the containers always disappear, along with their logs. I think in the future we'll want to have some sort of user-specifiable setting, or mode determined by environment variable. The other option is to just stop the containers by default, and just start instead of creating new ones when they exist already. I feel pulled towards the always ephemeral container approach though.

Alright, create & teardown is good for elasticsearch and the network. Now I need to start the service on hub start, and listen for the shutdown event from ember-cli.


# Ideas to revisit
- Mode to keep or auto-remove containers

