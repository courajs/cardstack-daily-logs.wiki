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