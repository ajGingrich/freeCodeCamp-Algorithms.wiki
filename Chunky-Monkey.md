Write a function that splits an array (first argument) into groups the length of `size` (second argument) and returns them as a two-dimensional array.

#### Javascript
```javascript
function chunkArrayInGroups(arr, size) {
    var a = [];
    var x = [];
    for (var i=0; i < (arr.length/size); i++) {
        x = arr.slice(size*i, size*(i+1));
        a.push(x);
    }
    return a;
}

chunkArrayInGroups(["a", "b", "c", "d"], 2);

```

#### Java
```java
import java.util.Arrays;

public class Algorithm {
    public static void main(String[] args) {

        int[] param = {0, 1, 2, 3, 4, 5};

        //convert deep to String to print for checking
        String result = Arrays.deepToString(chunkyMonkey(param, 3));
        System.out.println(result);
    }

    private static int[][] chunkyMonkey(int[] arr, int size) {

        int length = arr.length/size;
        //if it is not a whole number, round the length up
        if (arr.length % size != 0) {
            length++;
        }

        int[][] res = new int[length][];

        for (int i=0; i < length; i++) {
            //trim empty values if they exist
            if (size*(i+1) > arr.length) {
                res[i] = (Arrays.copyOfRange(arr, size*i, arr.length));
            } else {
                res[i] = (Arrays.copyOfRange(arr, size*i, size*(i+1)));
            }
        }
        return res;
    }
}
```

#### Python
```python
import math


def chunky_monkey(arr, size):
    res = []
    for i in range(0, math.ceil(len(arr)/size)):
        res.append(arr[size*i:size*(i+1)])
    return res

result = chunky_monkey([0, 1, 2, 3, 4, 5, 6], 3)
print(result)
```