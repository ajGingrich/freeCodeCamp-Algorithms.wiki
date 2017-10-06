Sum all the prime numbers up to and including the provided number.

A prime number is defined as a number greater than one and having only two divisors, one and itself. For example, 2 is a prime number because it's only divisible by one and two.

The provided number may not be a prime.

#### Javascript
```javascript
function sumPrimes(num) {
    var arr = [];
    var allNumbers = [];
    var i, j;
    //make array of all numbers
    // get prime numbers
    for (i=2; i <=num; i++) {
        if (!allNumbers[i]) {
            arr.push(i);
            for (j=i << 1; j <=num; j += i ) {
                allNumbers[j]=true;
            }
        }
    }
    console.log(arr);
    //sum them
    var sum = 0;
    for (var k = 0; k <arr.length; k++) {
        sum += arr[k];
    }

    return sum;
}

sumPrimes(10);
```

#### Java
```java
```

#### Python
```python
```