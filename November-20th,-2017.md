## Logger expects
```
await expectInfo(/the message/, { allowed: ['trace', 'debug'], count: 2 }, async function() {
  // do thing that causes log message
});
```
By default,
- `allowed` is `['trace', 'debug', 'info']`
- `count` is 1

The options object is optional, you can just pass the message pattern and the function

We want to call expect on the module instance. How do we react accordingly in the logger instances?
- Reach out and check state on the global logger?
- \* Go through function on module that will handle the checks, and not actually outputting to stderr.
- in expect hook, reach into all instances and change state?
- share a mutable object between the two?

## Other logger changes
- Format a _logger_ with a formatter, not globally

- index.js will instantiate global one if necessary
  - then call `.getAPI(versionString)` on it.
  - think about global upgrade case

## Concrete stuff to help with in cardstack.com
- Polished deployment and monitoring
- ember-cli-deploy for DO, AWS
- monitoring
  - how to specify docker containers and keep them alive
  - ec2 - if the docker daemon restarts, it will restart containers
  - alert conditions framework infrastructure
  - Add unique identifier per-request so that you can follow causality in logs
  - separate elasticsearch instance for log messages