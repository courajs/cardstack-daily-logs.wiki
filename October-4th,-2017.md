# Goal
- Get local module binding all set up
- Hash out how container log collation should work with Ed

# Workday notes
Ok, so first I just need to pull in the dependency crawler from the POC, and make it go via `dependencies` and `resolve`, rather than reading directories for symlinks.

Here's the POC version: https://github.com/cardstack/cardstack/blob/9aa5086d52e6f5622c7c5b1d810bc20dbf4c1a5c/packages/hub/container-stuff/list-linked-packages.js



# Random thoughts
- Can you have .dockerignore files in subdirectories? [Nope][recursive-dockerignore]. But while searching, I found some interesting stuff:
- It seems like it's not actually that bad to just tar stuff up yourself: https://github.com/moby/moby/issues/12971#issuecomment-138134947

[recursive-dockerignore]: https://github.com/moby/moby/issues/20944