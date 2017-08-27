Return the factorial of the provided integer.

If the integer is represented with the letter n, a factorial is the product of all positive integers less than or equal to n.

Factorials are often represented with the shorthand notation `n!`

For example: `5! = 1 * 2 * 3 * 4 * 5 = 120`

#### Javascript
``` javascript
function factorialize(num) {
    var a = 1;
    if (num === 0) {
        return a;
    }
    else {
        for (var i = 1; i <= num; i++) {
            a *= i;
        }
        return a;
    }
}
```

#### Java
```java
public class Algorithm {
    public static void main(String[] args) {

        int factorial = factorializeNumber(8);
        System.out.println(factorial);
    }

    public static int factorializeNumber(int x) {

        int sum = 1;
        //check if one
        if (x == 1) {
            return sum;
        } else {
            for (int i=1; i <= x; i++ ) {
                sum *= i;
            }
        }
        return sum;
    }
}
```

#### Python
```python
def factorialize_number(num):
    total = 1
    # check if one first
    if num == 1:
        return total
    else:
        for x in range(1, num+1):
            total *= x
    return total

factorial = factorialize_number(8)
print(factorial)
```