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
import java.util.*;

public class Algorithm {
    public static void main(String[] args) {

        Integer result = sumFibs(75024);
        System.out.println(result);
    }

    private static Integer sumFibs(Integer num) {
        ArrayList<Integer> sequence = new ArrayList<>();
        sequence.add(1);
        sequence.add(1);
        Integer sum = 2;
        Integer fib = 2;
        
        while (fib <= num) {
            if (fib % 2 != 0) sum += fib;
            fib = sequence.get(sequence.size()-1) + sequence.get(sequence.size()-2);
            sequence.add(fib);
        }

        return sum;
    }
}
```

#### Python
```python
def sum_fibs(num):
    sequence = [1, 1]
    res = 2
    fib = 2

    while fib <= num:
        if fib % 2 != 0:
            res += fib
        fib = sequence[len(sequence) - 1] + sequence[len(sequence) - 2]
        sequence.append(fib)

    return res

result = sum_fibs(4000000)
print(result)
```