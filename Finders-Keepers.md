Create a function that looks through an array (first argument) and returns the first element in the array that passes a truth test (second argument).

#### Javascript
```javascript
function findElement(arr, func) {
    var x = arr.filter(func);
    var num = x[0];
    return num;
}

findElement([1, 2, 3, 4], function(num){ return num % 2 === 0; });
```

#### Java
```java
public class Algorithm {

    public static void main(String[] args) {
        int[] param = {1, 3, 24, 5, 8, 9};
        
        Integer res = filter(param, (i) -> i % 2 == 0);
        System.out.println(res);
    }

    interface passFunc {
        boolean test(int num);
    }

    private static Integer filter(int[] arr, passFunc lambda) {
        int[] filteredNumbers = Arrays.stream( arr ).filter( i -> lambda.test(i)).toArray();
        if (filteredNumbers.length > 0) {
            return filteredNumbers[0];
        }
        return null;
    }
}
```

#### Python
```python
def finders_keepers(arr, func):
    res = filter(func, arr)
    if len(res) > 1:
        return res[0]
    else:
        return None

result = finders_keepers([1, 3, 5, 8, 9, 10], lambda num: num % 2 == 0)
print(result)
```