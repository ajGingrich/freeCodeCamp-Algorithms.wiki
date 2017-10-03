Write a function that takes two or more arrays and returns a new array of unique values in the order of the original provided arrays.

In other words, all values present from all arrays should be included in their original order, but with no duplicates in the final array.

The unique numbers should be sorted by their original order, but the final array should not be sorted in numerical order.

#### Javascript
```javascript
function uniteUnique(arr) {
    var args = Array.prototype.slice.call(arguments);
    var array = [];
    //split into multiple arrays
    for (var j=0; j <args.length; j++ ) {
        var x = args[j];
        for (var i=0; i <x.length; i++) {
            var index = x[i];
            if (array.indexOf(index) == -1) {
                array.push(index);
            }
        }
    }
    return array;
}

uniteUnique([1, 3, 2], [5, 2, 1, 4], [2, 1]);
```

#### Java
```java
import java.util.*;

public class Algorithm {
    public static void main(String[] args) {

        ArrayList<Integer> first = new ArrayList<>(Arrays.asList(1, 2, 3));
        ArrayList<Integer> second = new ArrayList<>(Arrays.asList(5, 2, 1, 4));
        ArrayList<Integer> third = new ArrayList<>(Arrays.asList(2, 1));
        ArrayList<Integer> fourth = new ArrayList<>(Arrays.asList(6, 7, 8));

        List<Integer> result = uniteUnique(first, second, third, fourth);
        System.out.println(result);
    }

    private static List<Integer> uniteUnique(ArrayList<Integer>... args) {
        List<Integer> res = new ArrayList<>();

        for (int i=0; i<args.length; i++) {
            for (Integer num: args[i]) {
                if (!res.contains(num)) {
                    res.add(num);
                }
            }
        }
        return res;
    }
}
```

#### Python
```python
def unite_unique(*args):
    res = []
    for arr in args:
        for num in arr:
            if num not in res:
                res.append(num)
    return res

result = unite_unique([1, 3, 2], [1, [5]], [2, [4]])
print(result)
```