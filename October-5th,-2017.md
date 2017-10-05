# Goal
Finish local module linking today

# Workday notes
Ok, after [extending `tar-fs`][tar-pr] to allow more complex archive manipulation, I managed to create a good context archive, suitable for piping to `docker build`. The code is in [its own repo][tarbaby], but should be easy to pull into cardstack.

Now that we're building this in-memory context for the docker build, I should definitely comment/document about that structure, and how it's used by the dockerfile. It will be hard for someone else coming in to piece that information together themselves.

I'm looking into making an ember-cli command, because we probably want `hub:build`, `hub:start`, and `hub:stop`. I know ember-cli commands internally delegate to tasks, so I looked into whether we should create tasks. But it seems to me the task api isn't especially public. In fact, the list of tasks comes explicitly from [the `lib/tasks` folder of ember-cli](https://github.com/ember-cli/ember-cli/blob/1e1e7ab4fd1c9d981bee16e984a48299bae6c98f/lib/cli/index.js#L39).

So, we can make commands, but we don't leverage the tasks architecture of ember-cli. Seems like something they might want to expose, but we can totally make do just with well-factored source files.

Alright, let's make the `hub:build` command do the current build behavior, not any of the smart linking stuff yet, just a refactor from inline by `ember serve` to independently runnable.



[tar-pr]: https://github.com/mafintosh/tar-fs/pull/65
[tarbaby]: https://github.com/courajs/tarbaby/blob/master/subdir/app/tar.js