Well, now that I have a workaround, I'd like to make some progress on the live query stuff itself.

Ed mentioned using the scenario things, demonstrated in the model tests.

But actually, I'd like to prioritize a sorta working feature, so I can say that at standup tomorrow.

- How are we going to get the invalidation information from the indexers to the live-query plugin? It will be common to not have the live-query plugin installed at all. So, can we dynamically check for live-query, sort of like package.json's `optionalDependencies`? Or, do we need some feature type to be able to hook in at that level?

- Live queries will all be read-only, and we don't have fine-grained read permissions yet. Do we have *any* read permissions yet? So, can I drop auth stuff for now?