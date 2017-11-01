# Today's threads
- fork `debug`, so we can add log levels, global config, and a way to output errors that won't stop showing because of the `DEBUG` setting
- Minimize heartbeat port usage for checking if the hub is up from ember-cli
- use lerna bootstrap to speed up image builds

# Notes
## Topics to chat with Ed
- EmberConf talk ideas?
- Ethereum stuff
- lerna bootstrap vs yarn workspaces
- unsuppressible broccoli error?

## Debug
- MIT license, fine to fork
- Add in the logging level stuff
- Add ability to set level that shows despite channel choice
- Add ability to set global config defaults
- Maybe, throw error if you try to config after a logger has been instantiated. That way, global config is optional, but enforced to be before any logging

## Lerna
- We should endeavor to re-use caching layers in the base image as well, as that will mean smaller downloads for future image tags