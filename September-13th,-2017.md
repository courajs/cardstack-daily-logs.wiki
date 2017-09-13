# Ed call

Feature flagging is good, so we can get this merged

If it's a smaller refactor, I may want to just run server.js in another process, instead of in a container

Todo:
- [ ] make dev binding be easy - either some switch/config, or automatically detect the symlink
- [ ] integration
- [ ] better timeout and stdio for elasticsearch
- [ ] startup cleanup (index.js)
- [ ] elasticsearch healthcheck
- [ ] broccoli build
- [ ] Dockerfile generation & build
- [ ] fetching images?