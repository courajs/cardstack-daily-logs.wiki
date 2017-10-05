# Goal
- Get local module binding all set up
- Hash out how container log collation should work with Ed

# Workday notes
Ok, so first I just need to pull in the dependency crawler from the POC, and make it go via `dependencies` and `resolve`, rather than reading directories for symlinks.

Here's the POC version: https://github.com/cardstack/cardstack/blob/9aa5086d52e6f5622c7c5b1d810bc20dbf4c1a5c/packages/hub/container-stuff/list-linked-packages.js

Alright, I was just thinking maybe we should tar this stuff up ourself for the docker build context. It shouldn't mess with our image layer caching, because that's [based on checksums][docker-cache]. Then, we won't need people to keep things in a certain folder at all.

Ok, it's doable, if slightly awkward, to make the context ourselves.

# Ed
Stretch for emberfest - docker build & deploy
- Move to hub:start command, logging makes sense

# Tar-fs
Ed noticed I was tar-ing, then extracting, then re-tarring. That was the easy way code-wise to do it, but obviously isn't computationally efficient. It would've been fine for an initial implementation, but we started hitting some very strange issues. So, I'm gonna read the (fairly short) tar-fs source, and make a more ideal solution.

Alright, ended up with a [pull request to `tar-fs`](https://github.com/mafintosh/tar-fs/pull/65). Basically, we're allowed to pass an existing pack stream to `tar.pack`, which is _almost_ good enough to merge multiple directories and include generated files. The one problem is that it automatically finalizes the stream, meaning we can no longer add anything else to the archive. By just making that an option, we enable all sorts of clever stream munging.


# Random thoughts
- Can you have .dockerignore files in subdirectories? [Nope][recursive-dockerignore]. But while searching, I found some interesting stuff:
- It seems like it's not actually that bad to just tar stuff up yourself: https://github.com/moby/moby/issues/12971#issuecomment-138134947
- Ok, thinking about tar streams and such. In node, does a writable stream close itself if a stream piped into it ends? Ah, you can just set the `end` option of `readable.pipe` to false.

[recursive-dockerignore]: https://github.com/moby/moby/issues/20944
[docker-cache]: https://docs.docker.com/engine/userguide/eng-image/dockerfile_best-practices/#build-cache