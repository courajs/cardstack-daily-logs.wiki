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
/thing # ls subdir
image-file
```



# Random thoughts
- We're really gonna have to solve collating logs from many containers at some point.