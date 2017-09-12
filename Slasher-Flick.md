Return the remaining elements of an array after chopping off `n` elements from the head.

The head means the beginning of the array, or the zeroth index.

#### Javascript
```javascript
function slasher(arr, howMany) {
    arr.splice(0,howMany);
    return arr;
}

slasher([1, 2, 3], 2);
```

#### Java
```java
import java.util.*;

public class HelloWorld {
    public static void main(String[] args) {

        //use this for integer array
        int[] param = {1, 2, 3};
        String result = Arrays.toString(intSlasherFlick(param, 8));

        //user this for string array
        //String[] param = {"burgers", "fries", "shake"};
        //String result = Arrays.toString(stringSlasherFlick(param, 1));

        System.out.println(result);
    }

    private static String[] stringSlasherFlick(String[] arr, int num) {
        if (num > arr.length) {
            return new String[] {};
        }
        return Arrays.copyOfRange(arr, num, arr.length);
    }

    private static int[] intSlasherFlick(int[] arr, int num) {
        if (num > arr.length) {
            return new int[] {};
        }
        return Arrays.copyOfRange(arr, num, arr.length);
    }
}
```

#### Python
```python
def slasher_flick(arr, num):
    return arr[num:]

result = slasher_flick([1, 2, "chicken", 3, "potatoes", "cheese", 4], 5)
print(result)
```