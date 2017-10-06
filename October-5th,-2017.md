# Goal
Finish local module linking today

# Workday notes
Ok, after [extending `tar-fs`][tar-pr] to allow more complex archive manipulation, I managed to create a good context archive, suitable for piping to `docker build`. The code is in [its own repo][tarbaby], but should be easy to pull into cardstack.

Now that we're building this in-memory context for the docker build, I should definitely comment/document about that structure, and how it's used by the dockerfile. It will be hard for someone else coming in to piece that information together themselves.

I'm looking into making an ember-cli command, because we probably want `hub:build`, `hub:start`, and `hub:stop`. I know ember-cli commands internally delegate to tasks, so I looked into whether we should create tasks. But it seems to me the task api isn't especially public. In fact, the list of tasks comes explicitly from [the `lib/tasks` folder of ember-cli](https://github.com/ember-cli/ember-cli/blob/1e1e7ab4fd1c9d981bee16e984a48299bae6c98f/lib/cli/index.js#L39).

So, we can make commands, but we don't leverage the tasks architecture of ember-cli. Seems like something they might want to expose, but we can totally make do just with well-factored source files.

Alright, let's make the `hub:build` command do the current build behavior, not any of the smart linking stuff yet, just a refactor from inline by `ember serve` to independently runnable.

Alright, the API for providing a command from an ember-cli addon is not super-well documented. Internally it looked like ember-cli is [calling new for any command it finds][calls-new], but I've seen [addons exporting just a POJO, not extending `Command`][export-pojo]. But it turns out, when loading addons, if you export a class it just uses it, but if you export a POJO, it just [uses it to extend `Command`][extend-command].

Under the hood, [`Command#parseArgs`][parse-args] uses [`nopt`](https://github.com/npm/nopt).

Ok, got command running & argument parsing understood. Now, can I stream the docker build output to this.ui somehow, or something?

Ok, let's pull in the module linkage crawling.




[tar-pr]: https://github.com/mafintosh/tar-fs/pull/65
[tarbaby]: https://github.com/courajs/tarbaby/blob/master/subdir/app/tar.js
[calls-new]: https://github.com/ember-cli/ember-cli/blob/73a06c4a839fd3deadcc0f9a0ff736fc5d04bef6/lib/cli/cli.js#L102
[export-pojo]: https://github.com/seawatts/ember-cli-commands/blob/40e410010af2cd61422017a4c735d9d6d3582ae4/lib/commands/upgrade.js#L5
[extend-command]: https://github.com/ember-cli/ember-cli/blob/591d72723b6fe9844a171c45be5f6ed541203adc/lib/models/project.js#L476
[parse-args]: https://github.com/ember-cli/ember-cli/blob/73a06c4a839fd3deadcc0f9a0ff736fc5d04bef6/lib/models/command.js#L540

# Random thoughts
- ember-cli documentation could really use some love, especially around addon APIs, escpecially around command stuff. There should be explicit documentation about how to add a command from your addon, about the format of `anonymousOptions` and `availableOptions`, etc.
- addon commands are named in two places - one in the `includedCommands()` hash, and one as the `name` property of the command itself. Are these different? Are they both necessary?