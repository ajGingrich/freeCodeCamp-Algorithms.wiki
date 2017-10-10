Flatten a nested array. You must account for varying levels of nesting.

#### Javascript
```javascript
function steamrollArray(arr) {
    var x = [];

    // run through original array
    for (var i=0; i <arr.length; i++) {
        if (Array.isArray(arr[i])) {
            x = x.concat(arr[i]);
        }
        else {
            x.push(arr[i]);
        }
    }
    //run through partial flattened x
    for (var j=0; j< x.length; j++) {
        if (Array.isArray(x[j])) {
            x = x.concat(x[j]);
        }
    }
    // delete additional arrays
    for (var k=x.length -1; k >= 0; k--) {
        if (Array.isArray(x[k])) {
            x.splice(k, 1);
        }
    }
    return x;
}

steamrollArray([1, [2], [3, [[4]]]]);
```

#### Java
```java
import java.util.*;
import java.util.stream.*;

public class Algorithm {

    public static void main(String[] args) {
        Object[] param = { 1, new Object[]{ 2 }, new Object[]{ 3, new Object[] {new Object[] {4}} }};
        //System.out.println("original: "+ Arrays.deepToString(param));

        int[] res = steamrollArray(param).mapToInt(Integer.class::cast).toArray();
        System.out.println(Arrays.toString(res));
    }

    private static Stream<Object> steamrollArray(Object[] array) {
        return Arrays.stream(array)
                .flatMap(o -> o instanceof Object[]? steamrollArray((Object[])o): Stream.of(o));
    }
}
```

#### Python
```python
import collections


# no strings allowed because it will exceed callstack with recursion
def steamroll_list(x):
    if isinstance(x, collections.Iterable):
        return [a for i in x for a in steamroll_list(i)]
    else:
        return [x]

result = steamroll_list([1, [2], [3, [[4]]]])
print(result)
```