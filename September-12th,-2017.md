# Today's goal
Add heartbeat to hub/ember-cli communication, shut down when it times out. After that, maybe go clean up some of the "random things to revisit". Then ping Ed, see if he wants to test. Then, move on either to dynamic Dockerfile generation, or fixing code generation.

# Workday notes
Ok, got ember-cli to send a `shutdown` message after 30 seconds. The hub shuts down & cleans up in reponse!

Now, let's add the heartbeat.

Done! We probably want to go through this more thoroughly and make sure we handle the case of killing ember-cli during hub startup.

So, this was all done by locally binding the hub code manually over the one installed in the container. Next is to publish a preview version, and test that things actually work without the local binding.

Hm, so I could publish a preview version of only `@cardstack/hub`, but I'll use this opportunity to look at `lerna publish` and see when I'm supposed to use that.

- https://gist.github.com/nolanlawson/457cdb309c9ec5b39f0d420266a9faa4
- https://github.com/boennemann/alle
- https://github.com/lerna/lerna#publish

I guess we're in fixed/locked mode, because it's the default.

Ah, I should also look into yarn workspaces again. Do they have a publish variant also?

- https://yarnpkg.com/en/docs/workspaces

It looks like there's no `yarn workspace publish-all` or anything like that, at the moment. It looks like new versions of lerna support using workspaces. This basically means you don't need to use `lerna bootstrap`, you can just `yarn install`. Then you can still use lerna for publishing.