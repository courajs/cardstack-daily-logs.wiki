# Today's goal
Get container stuff integrated with `master` behind a feature flag, and open a PR

# Workday notes
I'm "streaming" today! Not actually streaming, just recording a video. But the idea is it would be really cool to have a regular stream of Cardstack development, so I'm testing it out and getting in the habit.

So my container stuff is based pretty far behind cardstack/master. How far behind?

I'm still on the `courajs/cardstack` as my `origin` remote, with `cardstack/cardstack` as my `upstream` remote. I'd like to push what I need to, and switch to just using `cardstack/cardstack` as origin, since I now have commit access.

I had a few branches on my fork, `hub` and `auth`, that I can't remember why I made them. But they're pushed to my fork, so I can explore them later to see if there's anything valuable.

The important branches I have locally are `containers` and `container-integration`. `containers` has important proof-of-concept stuff with the plugin loader and stuff, so I'd like to push that. My push was rejected though, so I'm trying to figure out why. It looks like someone rebased it? Maybe me?

