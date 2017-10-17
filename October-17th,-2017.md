# Today's goal
Get code generation into the build. Should be doable

# Workday notes
Ok, yesterday I got pretty familiar with broccoli and the ember-cli build. How does the current broccoli connector work, what no longer works, and thus I'll need to replace?
How it works:
- BroccoliConnector is instantiated in addon#init
- `treeForVendor` in the ember addon returns a simple funnel around connector.tree (which just moves from a folder named by the branch to a `cardstack` folder)
- connector.tree is a plugin
- The `buildError` and `postBuild` hooks of the addon notify the connector.

Ok anyway, I was able to simplify it a lot, since it only really applies in the dev case, where ember-cli is driving the hub.
```
courajs [1:47 PM] 
So I’m hooking the broccoli connector to just use the `/codegen` endpoint

Edward Faulkner [1:48 PM] 
ooh, makes sense

courajs [1:48 PM] 
But based on what you said about CI stuff, I think we can also simplify it some
Like we don’t really need notification of when a build succeeds
Since in dev, it’s enough just to “kick it off”, and the live-reload will kick in
And it won’t really make sense in prod until we’ve first-classed the CI/CD stuff
Does that sound right?
Also, it’s currently generating code for all branches in the broccoli plugin
We could generate for just the default branch, right?

Edward Faulkner [2:10 PM] 
default branch only seems fine. I think I did it the way it is because I was still thinking about how to prebuilt other branches, so they’re ready as static files. It’s fine to simplify that.
You may be right about not needing to track build completion. It may be leftover from an earlier iteration where I assumed broccoli would be running even to support the /codegen endpoint
but I managed to not use broccoli there (partly by not letting code generators expect to get transpilation)
the requirements are (1) a test suite that POSTs a schema change and then immediately GETs the codegen endpoint should get the correct updated code, and (2) the initial build when you first start ember-cli isn’t broken due to missing codegen output — it should wait until the code generators have completed.
```

First, I'll just _assume_ the hub is already booted up, and get a successful build with codegen. Then, I'll have it open a `HubConnection` and wait for the ready message, to allow for a slowly starting server.