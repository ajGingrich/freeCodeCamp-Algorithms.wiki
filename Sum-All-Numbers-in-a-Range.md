We'll pass you an array of two numbers. Return the sum of those two numbers and all numbers between them.

The lowest number will not always come first.

#### Javascript
```javascript
function sumAll(arr) {
    var min = arr.reduce(function(a,b) {
        return Math.min(a,b)});
    var max = arr.reduce(function(a,b) {
        return Math.max(a,b)});
    var sum = 0;

    for (var i= min; i <= max; i++) {
        sum += i;
    }
    return sum;
}

sumAll([4, 1]);
```

#### Java
```java
public class Algorithm {
    public static void main(String[] args) {

        int[] param = {5, 10};
        int result = sumRange(param);
        System.out.println(result);
    }

    private static int sumRange(int[] input) {
        int res = 0;
        if (input[0] > input[1]) {
            for (int i=input[0]; i>=input[1]; i--) {
                res += i;
            }
        } else {
            for (int i=input[0]; i<=input[1]; i++) {
                res += i;
            }
        }
        return res;
    }
}
```

#### Python
```python
def sum_range(arr):
    res = 0
    if arr[0] > arr[1]:
        for num in range(arr[0], arr[1]-1, -1):
            res += num
    else:
        for num in range(arr[0], arr[1]+1):
            res += num
    return res

result = sum_range([5, 10])
print(result)
```