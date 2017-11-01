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
### Notes
Balance of
- visionary
- meat & potatoes - here's a problem, here's an addon
- beginner friendly, how do events work?
- a few tangential (ember on the blockchain)
- ember on the blockchain ( build a cardstack ember app with ethereum indexer)
  - help emberconf audience level up in distributed computing knowledge
- there was a cool talk a few emberconfs ago by chris meckle conf about commutable data types
- file an ember-cli issue about aborting the broccoli build in the `build` method
- maybe make 'ignore broccoli error' a little louder
- if lerna sees 
- just replace manual yarn install and link with lerna bootstrap
- build an app base image

- include actual hub try error in error message
- don't need pre-emptive check
- 500 - something broken in your hub
- not listening, start the hub
- log expect in auth package
- debug global config
  - formatters
  - default
  - expectations
  - multiple versions included via npm
- allow changing config after load, like test suite, or if a dep loaded it.
- node test runner does the pre-load env variable stuff
- preapre-node-tests

## Debug
- MIT license, fine to fork
- Add in the logging level stuff
- Add ability to set level that shows despite channel choice
- Add ability to set global config defaults
- Maybe, throw error if you try to config after a logger has been instantiated. That way, global config is optional, but enforced to be before any logging

## Lerna
- We should endeavor to re-use caching layers in the base image as well, as that will mean smaller downloads for future image tags