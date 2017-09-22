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