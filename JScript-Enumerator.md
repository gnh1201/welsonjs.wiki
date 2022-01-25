## JScript Enumerator

JScript has a class called Enumerator. This shows a small difference from the standard JavaScript.

For example, when accessing the value of an array, it is expressed as `arr(i)` instead of `arr[i]`. In this case, the type of array in JScript is marked as `unknown`, so in some cases, it has to be converted appropriately.

### Convert MS/JScript Enumerator to JSObject

```js
// MS JScript Enumerator to Array
if (!Enumerator.prototype.toArray) {
    Enumerator.prototype.toArray = function() {
        var a = [];
        for (; !this.atEnd(); this.moveNext()) {
            var x = {};
            var b = new Enumerator(this.item().Properties_);
            for (; !b.atEnd(); b.moveNext()) {
                var c = b.item();
                if (typeof c.value !== "unknown") {
                    x[c.name] = c.value;
                } else {
                    var i = 0, d = [];
                    while (true) {
                        try {
                            d.push(c.value(i));
                            i++;
                        } catch (e) {
                            break;
                        }
                    }
                    x[c.name] = d;
                }
            }
            a.push(x);
        }
        return a;
    };
}
```

### References
  * https://stackoverflow.com/questions/23513680/why-does-swbemservices-execquery-return-more-properties-than-requested
  * https://social.technet.microsoft.com/Forums/systemcenter/en-US/2a0078db-2053-4e21-9262-62ffbc156862/enumerating-fields-returned-with-a-wmi-query?forum=configmgrgeneral
  * http://www.java2s.com/Tutorial/JavaScript/0600__MS-JScript/Enumeratoritem.htm
  * https://stackoverflow.com/questions/973016/jscript-enumerator-and-list-of-properties
  * https://stackoverflow.com/questions/6346766/javascript-enumerator/6346909