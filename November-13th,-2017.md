# Notes
## How does `debug` work?

- `debug/node.js` sets a bunch of properties on its exports object, passes that to common, then sets the exports to the result.
  - `init` - function
    - gets passed one argument - a debug instance
    - supposedly creates and populates an `inspectOpts` hash on it with the same values as `exports.inspectOpts`
    - surprising to me that it works. Seems like it should actually be replacing the object with the new one before it gets a chance to read the values.
  - `log` - function
    - first arg formatting string, other args values
    - uses `util.format`
    - then outputs that string on stderr
  - `formatArgs` - function
    - transforms the first item in the array passed to it
    - prefixes with the channel name, and
    - either colors the message and adds the millisecond diff,
    - or just prefixes with the date
    - uses `this.namespace`, `this.useColor` (boolean, not function) and `this.color`
  - `save` - function - just persists the argument to process.env.DEBUG
  - `load` - function - just returns process.env.DEBUG
  - `useColors` - function
    - if specified, returns `colors` option
    - otherwise, returns whether stderr is a tty
  - `colors` - array of ints, presumably color codes
  - `inspectOpts` - a hash of options collected (once) from all `debug_*` environment variables

- `debug/common.js` - the main logic. One big function that returns a "debug instance"
  - receives an `env` value (the exports of `debug/node.js` listed above)
  - 