Given a positive integer `num`, return the sum of all odd Fibonacci numbers that are less than or equal to `num`.

The first two numbers in the Fibonacci sequence are 1 and 1. Every additional number in the sequence is the sum of the two previous numbers. The first six numbers of the Fibonacci sequence are 1, 1, 2, 3, 5 and 8.

For example, `sumFibs(10)` should return `10` because all odd Fibonacci numbers less than `10` are 1, 1, 3, and 5.

#### Javascript
```javascript
function sumFibs(num) {
    var fib = [1, 1, 2];
    //get fibs under numb into an array
    for (var i=2; i <= num; i++ ) {
        var x = fib[i]+fib[i-1];
        fib.push(x);

        if (fib[i] > num) {
            fib.splice(i);
            console.log("This is gay");
            break;
        }
        console.log(fib);
    }
    //only sum odd fibs
    var sum = 0;
    for (var j=0; j < fib.length; j++) {
        if (fib[j] % 2 != 0) {
            sum += fib[j];
        }
    }
    return sum;
}

sumFibs(4);
```

#### Java
```java
```

#### Python
```python
```