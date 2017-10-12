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
public class Algorithm {

    public static void main(String[] args) {

        // can't pass additional parameter in Java
        int res = addTogether(2);
        System.out.println(res);
    }

    private static int addTogether(int ...args) {
        int num1 = args[0];

        if (args.length == 2) {
            int num2 = args[1];
            return num1 + num2;
        } else {
            return add(num1);
        }
    }
    
    private static int add(int a, int ...args) {
        return a + args[0];
    }
}
```

#### Python
```python
def add_together(*kwargs):
    num1 = kwargs[0]

    def add(num):
        if isinstance(num, int):
            return num1 + num
        else:
            return None

    # check if first parameter is a number
    if not isinstance(num1, int):
        return None

    if len(kwargs) == 2:
        num2 = kwargs[1]
        try:
            return num1 + num2
        except TypeError:
            return None
    else:
        return add


result = add_together(2, "3")
print(result)
```