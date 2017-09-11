# Today's goal
First, just pairing with Ed for a while. Then, finish the orchestration spin-up and teardown, and heartbeat. That will get us to `ember serve` is complete, except missing code generation.

# Pairing with Ed

# Workday notes

Ok, so we ensure the docker network exists, the elasticsearch container is attached to it. Now the orchestrator container just needs to attach itself to that network.

To do that, we need the container id. Apparently the best way to get the container id is to check `/proc/self/cgroup`. This could probably be put in its own module, `docker-container-id`.

Ok, published `docker-container-id` real quick.