# Today's goal
Add heartbeat to hub/ember-cli communication, shut down when it times out. After that, maybe go clean up some of the "random things to revisit". Then ping Ed, see if he wants to test. Then, move on either to dynamic Dockerfile generation, or fixing code generation.

# Workday notes
Ok, got ember-cli to send a `shutdown` message after 30 seconds. The hub shuts down & cleans up in reponse!

Now, let's add the heartbeat.

Done! We probably want to go through this more thoroughly and make sure we handle the case of killing ember-cli during hub startup.

