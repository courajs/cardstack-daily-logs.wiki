# Tasks
## Get notification dummy app running
Current error: field "user" refers to missing related type "mock-users".

## Notification and live-query system
- We should store live-query state per-client
- Same user might have two clients open (phone + desktop, or just two tabs), which will have separate live query state
- I think we need anonymous sessions for unauthenticated clients (but, DoS vector?)
- We don't have read authorization yet, but we should go through the exact same code from json api and the live query system. We don't want two parallel copies of authorization logic.
- Can we leverage the same invalidation logic we use in the indexing layer to trigger live-query updates?

## Workflow models
- read and understand the workflow module
- posting a new message creates a new thread model, updates unread-count on "notification" module

## Current state of the module

## Thoughts & random other
- Should we be joining a single room per-client? How do we handle subscribing to publicly available data (CST price)?
- Are our socket connections encrypted? What about when it falls back to polling?
- If someone authenticates with a token over the socket connection, can we safely just mark that connection as "authenticated"? Or will we need them to re-send a bearer token with each request or something?
- Is there an idea of a notification system separate from the live query system? Are we building the live query stuff on top of the notification abstraction? Or are they one and the same?