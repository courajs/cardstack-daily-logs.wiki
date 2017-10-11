Ok, decided not to use yarn workspaces yet, because of the weird auto-install from github thing it does when versions don't match.

Now, how do we execute the bin/server command? I'm thinking maybe npx. It does the "magic" hidden install thing though, so we probably either want to use `--no-install` or `--call`.

npx seems to work.

Ok, opened the PR.

Technically, next thing on the list is code generation. But I think things will be a bit nicer if I get `ember hub:run` and `ember hub:start` working first.

Ah, we can have `hub:clean` that removes everything, and `hub:prune` which leaves the latest stuff.