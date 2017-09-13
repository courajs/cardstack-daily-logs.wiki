# Ed call

Feature flagging is good, so we can get this merged

If it's a smaller refactor, I may want to just run server.js in another process, instead of in a container

For symlinked stuff, it's ok to require those to be exactly one level up.

Volumes are stateful, which adds complexity. If we can base the volumes on images instead.

Todo:
- [ ] make dev binding be easy - either some switch/config, or automatically detect the symlink
- [ ] integration
- [ ] better timeout and stdio for elasticsearch
- [ ] startup cleanup (index.js)
- [ ] elasticsearch healthcheck
- [ ] broccoli build
- [ ] Dockerfile generation & build
- [ ] fetching images?