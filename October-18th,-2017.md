There's some weirdness of the docker image build, because he's doing stuff with a git submodule in the app repo.
- Crashes when trying to resolve devDependencies of sub-packages. Either let devDeps fail, or only crawl them at top level.

- Fix failing test & merge PR

# Containerized `ember test`
So earlier I changed 'ember serve' so it just notices if you don't have the hub running, and prompts you to start it yourself and exits. As I was thinking about making `ember test` automatically started the hub, I realized the addon hooks don't really know what command is being run or whatever. The earliest we officially know we're in an `ember test` run seems to be in the `testemMiddleware` hook. I suppose we could probably check for `process.env.EMBER_ENV === 'test'`, but that's slightly fragile (against weird things like `ember build --environment test`). Also, we can't do the same for `ember serve` vs `ember build`. We only really realize it's `ember serve` in the `serverMiddleware` hook.

So, in either case, I think we should probably check in the middleware hook for a running one. If it's running, use it. If it's not, display a message "starting the hub for you, but it's a little faster if you start it manually beforehand, also you can leave it running then, whereas we'll shut it down when we exit.

Although -- we need a running hub for the build anyway. Is there anything we do that we don't need the hub for? Yes, building the app image. Also, what about totally unrelated ember-cli actions, like `ember generate controller` or something?

Ok, so it's the creation of the `Builder` that causes our `included` hook to fire. Is there anything we do need the hub for that doesn't involve a build? I don't think currently. That'd be a good question for Ed.