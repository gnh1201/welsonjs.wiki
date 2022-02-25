## AsyncFunction

JScript does not support the `async` keyword. So, Wilson JS uses the `AsyncFunction` class made by itself.

### Examples

```js
var STD = require("lib/std");

function main(args) {
    [5, 4, 3, 2, 1].forEach(function(x) {
        new AsyncFunction(function() {
            sleep(x * 1000);
        }).run();
    });
}

exports.main = main;
```
