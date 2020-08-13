When you want to use the `Debug` module locally, but not necessarily require it to be installed by your app users, then you can add a conditional import in your script with `try-catch`. Here is an example code:

```javascript
let debugImp = { Debug: null };
try {
    debugImp = imports.debug;
} catch(e) {}
const { Debug } = debugImp;

let debug = (Debug)
    ? new Debug.Debugger('myapp').debug
    : () => {};

debug('debug is installed');
```