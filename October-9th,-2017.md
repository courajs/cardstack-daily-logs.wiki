Whoops, I missed a few days of notes. Things were just going so well! Anyway, I got the core docker building pretty much set up. Now I just want to integrate it with actually running the server. I also think I want to wrap things nicely in a few commands:
- `ember hub:run` Run the hub in the foreground
- `ember hub:start` Run the hub in the background
- `ember hub:stop` Stop a backgrounded hub
- `ember hub:shell` Maybe? Either attach a shell to a running hub container, or start a shell container from the hub image.
- `ember hub:clean` Maybe?

`hub:start` and `hub:run` shouldn't require the ember-cli heartbeats though.

Oy, these linked installs take forever. Should I look into using a yarn workspace?