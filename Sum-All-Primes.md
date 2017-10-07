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
public class Algorithm {
    public static void main(String[] args) {

        Integer result = sumPrimes(977);
        System.out.println(result);
    }

    private static Integer sumPrimes(Integer num) {
        Integer sum = 2; //add two from the beginning

        for (int i=3; i <= num; i++) {
            boolean prime = true;
            if (i % 2 == 0) continue;

            //only have to check until square root
            for (int j=3; j <= Math.sqrt(i); j+=2) {
                if (i % j == 0) {
                    prime = false;
                    break;
                }
            }
            if (prime) sum += i;
        }
        return sum;
    }
}
```

#### Python
```python
import math


def sum_primes(num):
    res = 2

    for i in range(3, num + 1):
        prime = True
        if i % 2 == 0:
            continue

        # only have to check only square root
        for j in range(3, int(math.sqrt(i)) + 1, 2):
            if i % j == 0:
                prime = False
                break

        if prime is True:
            res += i

    return res

result = sum_primes(841)
print(result)
```