# Short-term goal
Get my successful `ember serve` stuff integrated with current `master`, and switchable as a feature flag, so we can get it merged in.

# Workday notes
Right, there's also the issue with elasticsearch timing. It was pretty frustrating, so I should also fix that. Lemme look briefly into `HEALTHCHECK` stuff to see if it will be easy to do. If not, I can make a polling http loop or something to check health manually.

My impression is that it's pretty easy to specify a health check, but there's no simple `is-healthy` command, or a "wait til it's healthy and let me know" kinda thing.

Well, you can kinda use docker inspect to get the health information and parse that. I can also envision tapping into the docker event stream, and waiting for a `health_status` event about the particular container.

I'm also realizing though, that this may be something we want our full-featured orchestrator to handle for us someday instead (kubernetes probably). Maybe I should do a simple, more manual check of elasticsearch, until we do more research into kubernetes.

https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-probes/

Ok yeah, let's do some simple http loop for now.

# ! Don't forget to handle actual failures of the docker run !