# Workday notes
I didn't really take good notes, I'm filling them in now, the day after. Basically, I cleaned things up and opened https://github.com/cardstack/cardstack/pull/37.

I also looked more into Dockerfiles' VOLUME command, and how volumes get pre-populated with files.

# Random thoughts
- For locally linked modules, we can run yarn install while building the image. Then we can populate a volume with the contents quickly, then bind the source and mount those populated volumes on top.