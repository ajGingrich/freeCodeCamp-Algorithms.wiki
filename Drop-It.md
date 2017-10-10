Drop the elements of an array (first argument), starting from the front, until the predicate (second argument) returns `true`.

The second argument, `func`, is a function you'll use to test the first elements of the array to decide if you should drop it or not.

Return the rest of the array, otherwise return an empty array.

#### Javascript
```javascript
function dropElements(arr, func) {
    var i = 0;
    while (i < 20) {
        if (func(arr[i])) {
            break;
        }
        arr.shift();

    }

    return arr;
}
dropElements([1, 2, 3], function(n) {return n > 0;});
```

#### Java
```java
import java.util.*;

public class Algorithm {

    public static void main(String[] args) {
        ArrayList<Integer> param = new ArrayList<>(Arrays.asList(1, 2, 3, 7, 4));

        String res = Arrays.toString(dropElements(param, (i) -> i > 3).toArray());
        System.out.println(res);
    }

    interface passFunc {
        boolean test(int num);
    }

    private static ArrayList<Integer> dropElements(ArrayList<Integer> arr, passFunc lambda) {
        ArrayList<Integer> copy = new ArrayList<>(arr);

        for (int i: copy) {
            if (lambda.test(i)) {
                break;
            } else {
                arr.remove(0);
            }
        }
        return arr;
    }
}
```

#### Python
```python
def drop_elements(arr, func):
    copy = arr[:]

    for item in copy:
        if func(item):
            return arr
        else:
            del arr[0]
    return arr


result = drop_elements([1, 2, 3, 9, 2], lambda num: num > 2)
print(result)
```