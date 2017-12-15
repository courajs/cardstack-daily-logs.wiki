# Tasks
## Get notification dummy app running
Got it, just had to work around

## Notification and live-query system
- We should store live-query state per-client
- Same user might have two clients open (phone + desktop, or just two tabs), which will have separate live query state
- I think we need anonymous sessions for unauthenticated clients (but, DoS vector?)
- We don't have read authorization yet, but we should go through the exact same code from json api and the live query system. We don't want two parallel copies of authorization logic.
- Can we leverage the same invalidation logic we use in the indexing layer to trigger live-query updates?
- Because state is per-socket, we can manage subscription ids on either side if we want. I'm leaning client, because that's where the subscription request originates. So, the subscription service can manage a list of monotonically increasing ids.
- Socket server can do async verification for the query, and respond back with an authorized or an unauthorized. Unauthorized can lead to a warning on the client I guess?

## Workflow models
- read and understand the workflow module
- posting a new message creates a new thread model, updates unread-count on "notification" module

## Current state of the module
- Front-end service for subscribing/unsubscribing to a query
- Front-end computed for attaching a subscription to the lifecycle of a component.
- A hub messenger to send things via socket.io
- Cardstack module that starts a socket.io server
  - Supports fetching user session for a given bearer token
  - Has logic to check authorization for joining a "user" room, or simpler join to other rooms
  - Dumps notifications into the messenger every 10 seconds

## Thoughts & random other
- Should we be joining a single room per-client? How do we handle subscribing to publicly available data (CST price)?
- Are our socket connections encrypted? What about when it falls back to polling?
- If someone authenticates with a token over the socket connection, can we safely just mark that connection as "authenticated"? Or will we need them to re-send a bearer token with each request or something?
- Is there an idea of a notification system separate from the live query system? Are we building the live query stuff on top of the notification abstraction? Or are they one and the same?
- Should @cardstack/live-query depend on @cardstack/notifications?
- Should we create an initializer feature type?
  - Start socket.io server (actually listens on another port)
- Error handling for trying to subscribe to a non-existant record
- Error handling for trying to subscribe to something you're not authorized for
- Check validity of stored token, or at least clear it in response to an unauthorized response
  - https://github.com/cardstack/cardstack/issues/86
- Does socket.io have a reliable disconnect event server-side that we can use to clean up state and avoid a memory leak?
- Controlling branch stuff - some things you specify the branch, some things just come from the main branch. confusing? Maybe users should be the only cross-branch thing? Maybe nothing? Maybe a well-specified list? Just seems frustrating to have some things variable across branches, but others not. But, maybe it's just so hard to vary loaded plugins, sets of middleware, etc. across branches, that we should just encourage having a separate hub running for each branch. Or, just that only data can vary across branches. But since plugin configs are data, this gets fuzzy.


## Walkthrough of indexing with Ed
### Questions to answer
- btw, awesome to open a pull request with some context even if merging immediately. Not like I'm gonna block the merge, so you don't have to leave it open for me, but marking all the commits as related and including that PR comment for context is great.
- Conceptual overview of ES concepts I need to know? Mappings, etc
- What should we do if a live queried record is deleted?
- Should we start with `liveRecord` before moving to `liveQuery`?
- Can we resolve an arbitrary query to the list of record invalidations to watch for?
- What cause invalidations currently?
- What is `cardstack_source`?
- What were/are `cardstack_references`, and why did you remove them from the internal field check?
- Why not include the other ones, `cardstack_generation`, `cardstack_pristine`?
  - https://github.com/cardstack/cardstack/blob/b3a0fa7f5f086d41f02a3800aedfde7c7a4da662/packages/hub/schema/index.js#L149
- Do both the index and searchers combine for some queries? Or is it always primarily the index or the searchers? Or does any query go through searchers, but ES gives us searching through the index for built-in ES query types?
- Ah, added the seeds as a data source
- Controlling branch concept


## Notes from call with Ed
- live models package
- live query has to manage the set of matching records. Either slice and dice a persistent array, or just replace the array and rely on glimmer
- Have some end-to-end tests (check the models package, current testing infra should handle this)
- first pass, just any indexer update, refresh all live queries
- we already have dirtied (_touched) records, can we leverage that at the end of each index update cycle to notify watchers? (Make sure it works well with the bulk updates)
- per-user model representing their notifications
- single-model live query
- set query
- how do we optimize append-only, thousand-message long threads?
  - something cursor-based?
  - subscribe to know when some set would be invalidated, but in response you fetch only new messages, rather than re-fetching the whole set
- editing messages is just introducing a new message to the thread that says "hey I'm an edit to message 123"
- live query types
  - keep the actual query up to date
  - or, append-only mode, provide some increasing id
- Should we certify an append-only set, and the server could do optimizations?
- We should probably just send the whole set of arguments
- Messages in a thread
  - Should we expose a relationship endpoint?
- ES correctness guarantees
  - realTime - forces a re-index
  - build refresh=true, just lets you know when the bulk is done
  - or, all you know is when ES has accepted your thing.
- Easier to do a smart notifier in the writers, because you have new and old.
- Virtual models
  - Indexer - push something into the index
  - Searcher - 
- Command/query separation
  - ping somebody, or "approve" some thing.
- Live model (client) is actually harder than live query - what do you do when your model is deleted
- The live query should probably only be monitoring the page you're actually on.
- Create a thread
  - by just creating a message with no thread?
  - by creating a thread first, then creating a thread
  - by sending some sort of object graph to the server
  - create a thread with some initial property
  - send some thread creation command
- references are how you invalidate embedded records