# Today's goal
First, using locally linked deps (simple case, no native module support). Then get started on code generation across the docker boundary.

# Workday notes
I spent some time this morning finishing up work on a little something for myself that I started last night: [`mkchoice`](https://www.npmjs.com/package/mkchoice).

Ok, I ended up spending most of the day on it! It's something I've really been wanting for a while though, so I don't feel too bad about it.

So I thought about the "simple" form of locally linked dependency handling. The idea of the simple form was that it would be pretty easy, along the lines of the simple [binding of the hub][bind-hub] I'm doing over the copy installed inside the container. But I realized we can't really support nested linked modules, without building most of the system out. So, I think we should just make a quick, dumb system that only handles directly linked modules. That will be enough to let me link codegen locally, which I might need to fix it in container mode.

Is linking the app to codegen even going to work? Or does the hub need to be linked to the codegen? Seems like the app linking should be sufficient. Let's try it.

Hmmm the yarn install for building the image took 191 seconds this time! And it warned about network connection problems.

Well. It's built now. Maybe it was actual connection problems with the yarn registry?

I'm getting this error in the hub:
```
Fri, 29 Sep 2017 01:13:44 GMT cardstack/indexers Unexpected error in _updateLoop TypeError: Cannot read property 'length' of undefined
(node:5) UnhandledPromiseRejectionWarning: Unhandled promise rejection (rejection id: 1): TypeError: Cannot read property 'length' of undefined
TypeError: Cannot read property 'length' of undefined
    at new Field (/hub/app/node_modules/@cardstack/hub/schema/field.js:24:113)
    at findFields (/hub/app/node_modules/@cardstack/hub/schema-loader.js:94:28)
    at SchemaLoader.loadFrom (/hub/app/node_modules/@cardstack/hub/schema-loader.js:39:18)
    at <anonymous>
    at process._tickCallback (internal/process/next_tick.js:169:7)(node:5) [DEP0018] DeprecationWarning: Unhandled promise rejections are deprecated. In the future, promise rejections that are not handled will terminate the Node.js process with a non-zero exit code.
DeprecationWarning: Unhandled promise rejections are deprecated. In the future, promise rejections that are not handled will terminate the Node.js process with a non-zero exit code.
    at emitWarning (internal/process/promises.js:69:15)
    at emitPendingUnhandledRejections (internal/process/promises.js:86:11)
    at process._tickCallback (internal/process/next_tick.js:170:7)
```
I swear I saw this in the past, and clearing out elasticsearch fixed it. But it didn't seem to fix it this time.



[bind-hub]: https://github.com/cardstack/cardstack/blob/55809412dfa22da20f60f44021fc9b62acb5c289/packages/hub/start-hub-container.js#L140