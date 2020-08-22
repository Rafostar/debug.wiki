### Debug.Debugger
```javascript
let myApp = new Debug.Debugger(name, options)
```
`name` - set name of the created debugger object. The `myApp.debug()` function will be enabled automatically when `DEBUG` env variable contains a matching name.

`options` - an object containing configuration properties:
*  `color` - sets both name and time to specified color value (use either [Ink.Color](https://github.com/Rafostar/ink/wiki/Ink-Constants#inkcolor) or one of available [Ink.colorFrom...](https://github.com/Rafostar/ink/wiki/Ink-Functions) functions.
*  `high_precision` - set the time output to be more precise by showing microseconds (boolean - default: `false`)
*  `name_printer` - custom printer to use for displaying debugger name ([Ink.Printer](https://github.com/Rafostar/ink/wiki/Classes#inkprinter))
*  `message_printer` - custom printer to use for displaying provided text ([Ink.Printer](https://github.com/Rafostar/ink/wiki/Classes#inkprinter))
*  `time_printer` - custom printer to use for displaying elapsed time ([Ink.Printer](https://github.com/Rafostar/ink/wiki/Classes#inkprinter))
*  `enabled` - force enabled state (boolean)
*  `print_state` - print messages about enable state changes (boolean - default: `false`)
*  `json_space` - text indent when printing JSON (number - default: `2`)

#### Functions:
```javascript
myApp.debug(text) // Prints styled text into `stderr` with elapsed time since previous run.
```