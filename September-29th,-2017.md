# Today's goal
- Get simple linked modules working
- Start code generation

# Workday notes
Ok, so most of simple linked modules is done. Last time, we were getting unexpected heartbeat timeouts. I think it's because of the broccoli build.

So I keep getting an error with "cannot read property length of undefined" in the fields instantiator. Ed said he thinks that's a version incompatibility, so I'll try updating everything and see if it fixes it. Otherwise I'll have to dig in and figure out exactly what's going on.

Ugh, I'm getting dependency issues because of the second-level dependencies from the hub not being linked. I think I really just need to get the full local linking setup working.

Ok, let's just do the full linking solution. It's not gonna be too bad, just a couple days of work. I already have a POC, there are just two main changes to make.
1. Use deps/devDeps from package.json and the `resolve` module, instead of `readDir` and finding all symlinks
2. Do this as image layers, instead of using containers & volumes.

Ah yes, first thing is to see if we can mount a volume to pre-populate, make a binding that shadows it, then re-mount it to shadow a sub-directory.

So the answer seems to be that docker has some consistent mount ordering mechanism. I don't need to specify the mount point twice for the volume, I can just specify both the bind and the volume - it properly populates the volume with the image's contents, and shadows a bound directory with the same name:
```
FROM busybox
WORKDIR /thing
RUN mkdir /thing/subdir
RUN touch /thing/subdir/image-file
```
```
$ pwd
/Users/aaron/double-mounted-volumes
$ ls subdir
host-file
$ docker build -t double .
[...]
Successfully tagged double:latest
$ docker run -it --rm \
  --mount type=bind,src=/Users/aaron/double-mounted-volumes,dst=/thing \
  --mount type=volume,src=double-vol,dst=/thing/subdir \
  double sh
/thing # ls
Dockerfile subdir
/thing # ls subdir
image-file
```

Ok that's cool. That means we don't need to spin up some temporary container just to populate the volume or anything.

Now we need to figure out how to get the proper package.json files into the proper spots, run yarn install inside, then bind the local modules when running the containers.

The requirement of getting linked package.json files into the image, seems to introduce a bit of a constraint. We probably want to do the thing Ed has been mentioning, where we require all linked packages to be one level up from from the app or something.

The other option is to manually create the context tarbal, which will have all the necessary package files, rather than leaving it up to the docker cli. Then we could do some super-minimal context if we wanted, like with only package.json files. But if we always want the images to be shippable and runnable, then a minimal context isn't good, we want to build all packages in fully.

Is it confusing if there's a copy of the package in there, but we bind on top. So they can be doing development with their local copy, then ship the image, and it won't work, because it has an older copy from what was copied into the image? Should we just re-build instead of binding in? Re-builds could be pretty fast if we use caching layers properly, it would only be copying those files in.

So I think main options here are:
1. Minimal context with binding.
  - pro: no re-build on code changes
  - con: image is not runnable as-is, it requires binding in code
2. Full context with binding
  - pro: runnable as-is
  - pro: no re-build on code changes
  - con: May lead to confusion, as bound code during development differs from built-in code in image
3. Full context, no binding
  - pro: runnable as-is
  - con: re-build on every code change

I'm leaning #3. Least possibility for confusion, and the builds can probably be kept pretty fast if the copy is the final image layer.

Well, Ed said he thinks we're really gonna want binding, so we'll go with #2. It would only be out of sync until we do a re-build. Starting the server will re-build, as will any deploy commands, so we shouldn't accidentally deploy an older version than people expect.

Ok, so can we actually avoid mounting the volume if we just use the VOLUME command in the Dockerfile? Yes. it auto-mounts the volume, including pre-population, on top of the bound directory. Remember, once you VOLUME, build no longer modifies that folder:
```
FROM busybox
WORKDIR /thing
RUN mkdir /thing/subdir
RUN touch /thing/subdir/image-file
VOLUME /thing/subdir
```
```
$ pwd
/Users/aaron/double-mounted-volumes
$ ls subdir
host-file
$ docker build -t double .
[...]
Successfully tagged double:latest
$ docker run -it --rm \
  --mount type=bind,src=/Users/aaron/double-mounted-volumes,dst=/thing \
  double sh
/thing # ls
Dockerfile subdir
/thing # ls subdir
image-file
```

# Random thoughts
- We're really gonna have to solve collating logs from many containers at some point.