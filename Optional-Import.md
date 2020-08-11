When you want to use the `debug.js` script locally, but not necessarily require it to be installed by your app users, then you can add a conditional import in your script with `try-catch`. Here is an example code:

```javascript
let Debug, debug;
try {
    Debug = imports.debug;
} catch(e) {}

if(Debug) {
    debug = new Debug.Debugger('myapp').debug;
}
else {
    debug = () => {};
}

debug('debug is installed');
```