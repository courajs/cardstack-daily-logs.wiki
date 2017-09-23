# Goal
Work around the docker socket issue, and open the PR. Maybe get started on Dockerfile generation

# Workday notes
I wanna do some streaming today! I'd like to get the PR open first, so we can do some nice feature development on stream. I think the Dockerfile generation is a good candidate.

So! [`dockerfilejs`](https://www.npmjs.com/package/dockerfilejs) looks like it should do what we need. So, we'll put a step into the proper ember-cli hook to build the image. That build step will just be really fast if it's already been built, since the cache will match. What do we need in the Dockerfile? Here's the existing one from `basic-cardstack`:
```
FROM cardstack/hub
WORKDIR /hub/app
COPY package.json yarn.lock /hub/app/
RUN yarn install --frozen-lockfile
COPY . /hub/app/
ENV ELASTICSEARCH=http://elasticsearch:9200 \
    DEBUG=cardstack/*
CMD node /hub/app/node_modules/@cardstack/hub/bin/server.js /hub/app/cardstack/seeds/development -d --containerized
```

So most of this stuff is basically verbatim, non-dynamic. We can use `dockerfilejs` anyway, because it definitely will be dynamic in the future.

First iteration though, we should just do `docker build .`, and assume the dockerfile is there.

OMG Clarence showed up to the stream.

So we had to switch from `execFile` to `spawn`, to allow us to pipe to stdin.

Whoops, was actually writing to `process.stdin` instead of the child process' stdin.

Whoops, wrote to stdin, but never closed the stream, so docker just sat there waiting for more input. Using `writable.end(chunk)` instead of `writable.write(chunk)` fixes that.

Cool, we're working! I just have to do a little cleanup.

## Contenta
So DrupalCon Vienna is coming up next week, and some of the contenta people are talking about trying to set up a cardstack session. That would be cool! The experience of trying to get it all running last month was not super smooth, so it'd be good if we could iron out some of those problems ahead of time.

I think I can probably formulate a list of tasks/issues to get done, rather than doing it all myself.

One thing I want to do first is read up on the `VOLUME` pre-populating stuff. It seems important for database persistence and stuff.

Then, things to do:
- contenta_cardstack shouldn't really talk about contenta_docker, or docker at all. It should just say it needs a running contenta instance, and specify the OAuth config necessary. It should link to contenta_docker as an easy way to set one up.
- better document where to put auth tokens and stuff
- add a simple script to get the auth token
- stretch - proxy user's auth in drupal plugin, so that we only need the OAuth secret, and don't need to generate a valid authToken.
- make sure contenta_docker works correctly
- simplify how persistence works in contenta_docker. Ideally containers would be totally ephemeral, you would just spin a new one up from the image each time. Data would be automatically persisted on a volume, and you could just delete that volume to start over.
- make sure cardstack/elasticsearch:dev isn't doing that quick exit/crash thing
