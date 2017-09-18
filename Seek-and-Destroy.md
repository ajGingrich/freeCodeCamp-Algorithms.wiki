You will be provided with an initial array (the first argument in the destroyer function), followed by one or more arguments. Remove all elements from the initial array that are of the same value as these arguments.

#### Javascript
```javascript
function destroyer(arr) {
    var arrayFilter =  [];
    for (var i = 1; i <arguments.length; i++) {
        arrayFilter.push(arguments[i]);
    }

    for (var j=0; j <arguments.length; j++) {
        arr = (arr.filter(function(val) {
                return val != arrayFilter[j];
            })
        );
    }
    window.arguments = arguments;
    return(arr);
}

destroyer([1, 2, 3, 1, 2, 3], 2, 3);
```

#### Java
```java
import java.util.*;
import java.util.stream.Collectors;

public class Algorithm {
    public static void main(String[] args) {

        List<Integer> param = Arrays.asList(1, 2, 3, 1, 2, 3);
        
        List<Integer> result = seekDestroy(param, 2, 3);
        System.out.println(result);
    }

    private static List<Integer> seekDestroy(List<Integer> list, Integer... args) {
        List<Integer> arguments = Arrays.asList(args);
        return list.stream().filter(n -> !arguments.contains(n)).collect(Collectors.toList());
    }
}
```

#### Python
```python
def seek_destroy(l, *args):
    return filter(lambda x: x not in args, l)

result = seek_destroy(["tree", "hamburger", 53], "tree", 53)
print(result)
```