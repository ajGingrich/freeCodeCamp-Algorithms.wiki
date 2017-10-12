Create a function that sums two arguments together. If only one argument is provided, then return a function that expects one argument and returns the sum.

For example, `addTogether(2, 3)` should return `5`, and `addTogether(2)` should return a function.

Calling this returned function with a single argument will then return the sum:

`var sumTwoAnd = addTogether(2);`

`sumTwoAnd(3)` returns `5`.

If either argument isn't a valid number, return undefined.

#### Javascript
```javascript
function addTogether() {
    //get global arguments
    var arg1 = arguments[0];
    var arg2 = arguments[1];

    //set callback function
    var sum1 = function(z) {
        if (typeof z === "number") {
            return arg1 + z;
        }
    };

    //check to make sure they are numbers
    // &&
    if (typeof arg1 !== "number") {
        return undefined;
    }
    else {
        if (arguments.length == 2) {
            if (typeof arg1 === "number" && typeof arg2 === "number") {
                return  arg1 + arg2;
            }
        }
        else {
            return sum1;

        }
    }
}
```

#### Java
```java
```

#### Python
```python
```