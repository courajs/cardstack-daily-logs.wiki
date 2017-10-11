# Goal
Figure out weird startup connection issues, and open the PR!

# Workday notes
[Boroughgramming](http://brooklynjs.com) today!

So, Hassan helped look over the connection issues with me, it was pretty helpful to have an outside person to brainstorm with.

I thought that there was some issue with `nssocket` and `lazy` somehow thinking a connection was good when it wasn't. Turns out it was lower-level than that. Docker for Mac has some very surprising behavior around bound container ports.

So normally if you try to connect to a port that no one is bound to, the connection is refused (with ECONNREFUSED). If the connection succeeds, it means you now have a socket (a fairly reliable bi-directional communication channel) connected to the listener on that port. Normally this is your webserver, or your database, and you can talk as normal over the socket.

Now when you run a container, these ports aren't exposed by default. You have to tell Docker to allow incoming connections to the container on port X. If the app inside the container then binds to port X, you can connect from outside and everything works wonderfully!

The weirdness comes in when you tell docker to expose a port, but the app in the container doesn't actually listen on that port internally (or, perhaps, just takes a while to start up and doesn't listen immediately). If the container isn't listening on port X, I'd expect to get an ECONNREFUSED if I try to connect to port X. Turns out, the docker network proxy actually accepts the connection, so a socket is established. It then realizes the container isn't listening on that port, so it immediately closes the connection. ARGHHH! This is isn't documented ANYWHERE that I could find. So basically, if you're connecting to Docker stuff on your local machine, you have to expect the connection might succeed, but then quickly close, and you have to know that that means the container hasn't (yet) bound the port, and probably try again.

You can test this with `netcat`:
```
$ nc localhost 4567    #Exits immediately
$ echo $?
1
$ docker run -d --rm --publish 4567:4567 alpine sleep 100
82add967d6a875c5b7206d6d0158c0a2502901f0d3070f575f0cd395b81f067e
$ nc localhost 4567    #Exits immediately
$ echo $?
0
```

I found a few others complaining about this on the forum:
- https://forums.docker.com/t/port-forwarding-of-exposed-ports-behaves-unexpectedly/15807
- https://forums.docker.com/t/unbound-container-ports-accept-connections-when-using-expose-container-ports-on-localhost/18081/4

I'd like at some point to look through the [Docker Knowledgebase](https://success.docker.com/KBase) to see if there's information, as well as the [Docker for Mac issue tracker](https://github.com/docker/for-mac/issues), and maybe report this as an issue.

But, anyway, we can work around this in the meantime. Our ember-cli connector just needs to ping after it opens a socket. It should either quickly get a pong if the hub accepted the connection, or the connection will close if docker accepted it and realized the hub hadn't bound the port yet. If the connection closes we can just open a new one and try again.


# Random things
- What is the `docker run --privileged` flag? It looks like by default containers don't have device privileges, like creating cgroups or mounting filesystems or something. You would need --privileged if you were trying to run the docker engine inside of a container, for example.