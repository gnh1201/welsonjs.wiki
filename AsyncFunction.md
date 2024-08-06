## AsyncFunction

JScript does not support the `async` keyword. So, WelsonJS uses the `AsyncFunction` class made by itself.

### Examples

#### In the webbrowser
```js
var STD = require("lib/std");

function main(args) {
    [5, 4, 3, 2, 1].forEach(function(x) {
        new AsyncFunction(function() {
            sleep(x * 1000);
            console.log(x);
        }).run();
    });
}

exports.main = main;
```

#### In the console

```js
var STD = require("lib/std");

function onShoutcut(args) {
    [5, 4, 3, 2, 1].forEach(function(x) {
        sub_01.run();
    });
}

var sub_01 = new AsyncFunction(function(args) {
    var x = args[0];

    sleep(x * 1000);
    console.log(x);
});

function main(args) {
    // If this is completed, stop with an AsyncFunction.Resolved exception.
    AsyncFunction.Initialize(exports, args);

    // If it does not try to call an async function.
    onShoutcut(args);
}

exports.main = main;
exports.onShoutcut = onShoutcut;
exports.sub_01 = sub_01;
```
