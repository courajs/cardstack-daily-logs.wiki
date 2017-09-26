# Goal
Connect ember-cli back up to the hub for code generation, via `BroccoliConnector`. Also, stream it :)

# Workday notes
Ok, publicized the stream slightly. I'll tweet also when I go live. In the meantime, I want to look through the BroccoliConnector, understand things more thoroughly, and have a plan for how we're gonna approach things. Planning on stream is hard! 😫 Let's plan beforehand, and just stream the execution of the plan.

Alrighty. So, the existing broccoli connector.

It's instantiated in `index.js`, and defined in `broccoli-connector.js`.

It's instantiated in `init`, notified on build failure and success, and used to create the `vendor` tree. It's also passed _into_ the hub.

All it does inside the hub is have its `setSource` method called, with a promise for the code generators.

Alright. How does it work, and why does it need those failure and success notifications?

All `setSource` is, is [a resolver for the `this._codeGenerators` promise on the connector](https://github.com/cardstack/cardstack/blob/131e25600d8cda2c435b46c66dcbbb435eabad33/packages/hub/broccoli-connector.js?utf8=✓#L45).

Then, [`build()` always awaits it](https://github.com/cardstack/cardstack/blob/131e25600d8cda2c435b46c66dcbbb435eabad33/packages/hub/broccoli-connector.js?utf8=✓#L18). Once it's ready, (so the hub has loaded), builds will succeed. Then, it calls the code generator to generate the code, and writes that file to disk (within its assigned broccoli directory).

It looks like broccoli plugins have an `outputPath` property created by the superclass, which is where they should put files.

Here are [the docs for broccoli plugins](https://github.com/broccolijs/broccoli-plugin).

Ok, so we have [an instance of `WatchedDir`](https://github.com/cardstack/cardstack/blob/131e25600d8cda2c435b46c66dcbbb435eabad33/packages/hub/broccoli-connector.js?utf8=✓#L44). We can simply write any file change there to trigger a re-build.

What is this nonce business?

Each time we call `triggerRebuild`, we write a new "nonce" into the file, basically incrementing the number that's inside. This is to cause a new broccoli build via the `WatchedDir`. I wonder if we have to increment the number, because if we wrote just the same contents to the file, broccoli would see nothing actually changed, and not trigger the build?





# Random thoughts
- Hub doesn't depend on codegen, so its middleware isn't active by default
- I was thinking yesterday about using a volume to "capture" the contents of a container's node_modules directory, then bind-mounting a local folder over the package folder, and then re-mounting the volume onto the node_modules directory. No obvious reason it wouldn't work, but since we're re-binding over the same directory, some weird things might happen. It might also be that it notices the first mount will be totally shadowed by the bind-mount, and optimize it away. I should do a small experiment to find out
- Using environment variables to trigger behavior is awkward. Should we have a `.cardstackrc` or something? You should be able to do manually what ember-cli does for you, and it shouldn't be hard to figure out.