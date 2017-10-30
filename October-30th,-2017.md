# Today's task
Realized, talking with Ed, that building so much around the heartbeat socket wasn't really helping us. We were originally building so that `ember serve` would be the main thing spinning stuff up, but we've moved to a dedicated start command for the hub. This means in various places where we're checking that the hub is running, we can just hit the http api instead. So, I'll move stuff towards that.

# Notes
Failure to connect initially doesn't need to fail the build, because it will be caught by `included`.