```javascript
class Debugger(String debug_name, Object options)
```
`debug_name` - set name of the created debugger object. Once set, its `debug()` function will be enabled automatically when `DEBUG` env variable contains a matching name.

`options` - an object containing configuration properties:
*  `enabled` - change enabled state (boolean),
*  `name_font` - font to use for displaying debugger name (string [TextFont](https://github.com/Rafostar/gjs-debug/wiki/Constants#textfont)),
*  `name_color` - color to use for displaying debugger name (string [TextColor](https://github.com/Rafostar/gjs-debug/wiki/Constants#textcolor)),
*  `message_font` - font to use for displaying passed debug text (string [TextFont](https://github.com/Rafostar/gjs-debug/wiki/Constants#textfont)),
*  `message_color` - color to use for displaying passed debug text (string [TextColor](https://github.com/Rafostar/gjs-debug/wiki/Constants#textcolor)),
*  `time_font` - font to use for displaying time (string [TextFont](https://github.com/Rafostar/gjs-debug/wiki/Constants#textfont)),
*  `time_color` - color to use for displaying time (string [TextColor](https://github.com/Rafostar/gjs-debug/wiki/Constants#textcolor)),

All of the above properties can be changed at runtime.