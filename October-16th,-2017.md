Ok, got the the `/codegen` endpoint actually serving stuff. Now to hook it up with broccoli.

I'm questioning how codegen interacts with build & deploy though. Do we not actually include generated code in the bundle we deploy? Instead we always load it on the fly? Seems wasteful if it's never invalidated, but necessary if it's often invalidated. Will we restrict code generation to only work on schema models or something? Questions for Ed. His response:
```
Edward Faulkner [12:42 PM] 
I expect any given deployed version of the site to have a “default branch”. Static assets are compiled against that branch. If you want to run any other branch, you’re going to be fetching additional code on the fly.

Ultimately, we need to make CI/CD a first class concern in the framework. Schema changes and code changes should go down the same path. For the simple out-of-the-box use case, we’d have a containerized ember-cli service that can recompile and deploy your static assets directly from within the hub itself.  This would be simple and as good as your typical basic website naive deployment strategy.

More advanced users with higher uptime requirements would use a plugin that connects to their CI/CD infrastructure and changes would only promote from one branch to another after they have both passed tests and all required static assets are deployed.
```

So, the broccoli build should just fetch code for the default branch.

I can stick with the same file & nonce stuff, but I feel like I want to know a bit more about broccoli & ember-cli, to see if I feel like there's a better solution.

- Does ember-cli use `mergeTrees` on the output of all addons' `treeForApp/Addon/Vendor`, or maybe instead have a mergeAllFiles thing?
  - Yep, basically: https://github.com/ember-cli/ember-cli/blob/35536c7c378751a406766e836081aa47971d250b/lib/broccoli/ember-app.js#L1234
- How does rebuild/invalidation work? Seems like WatchedDir can cause it.
  - It seems the Builder watches directories, when encountering `source` nodes with `watched: true`: https://github.com/broccolijs/broccoli/blob/master/docs/node-api.md#source-nodes
- Can multiple builds be running simultaneously? When we write a nonce to a file, does it copy the whole tree to a tmp dir first, so that writing a new nonce shortly after can start another, non-interfering build?
  - Because inputPaths are stable, the only way this is possible is if the whole watched directory is copied to a temporary directory. I should check how broccoli handles change events happening during a build. Also check both broccolijs/broccoli and ember-cli/broccoli-builder.
  - Looks like any changes during a build just queue a single build to run immediately after the current one finishes: https://github.com/ember-cli/broccoli-sane-watcher/blob/223abaa7b84e8814736cf3ce3babd265a370b07b/index.js#L55
- What's the relationship between `inputNodes` passed to a Plugin's constructor, and `this.inputPaths` from inside the build function?
  - It seems likely inputPaths is created by the builder, and passed into [`_setup`](https://github.com/broccolijs/broccoli-plugin/blob/f4f2f7365fca1274f6a3beb5573c3691cc95855b/index.js#L92), either once or before every build.
- When is `Plugin#_setup` called?
  - Exactly once, before the first build: https://github.com/broccolijs/broccoli/blob/master/docs/node-api.md#transform-nodes
- Input, output, and cache paths are stable for the lifetime of the Plugin, although emptied before each re-build by default: https://github.com/broccolijs/broccoli-plugin#pluginprototypebuild