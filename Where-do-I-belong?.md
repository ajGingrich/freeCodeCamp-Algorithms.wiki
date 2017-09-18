Return the lowest index at which a value (second argument) should be inserted into an array (first argument) once it has been sorted. The returned value should be a number.

For example, `getIndexToIns([1,2,3,4], 1.5)` should return `1` because it is greater than `1` (index 0), but less than `2` (index 1).

Likewise, `getIndexToIns([20,3,5], 19)` should return `2` because once the array has been sorted it will look like `[3,5,20]` and `19` is less than `20` (index 2) and greater than 5 (index 1).

#### Javascript
```javascript
function getIndexToIns(arr, num) {
    var arrSorted = arr.sort(function(a,b) {
        return a - b;
    });
    if (num <= arrSorted[0]) {
        b = 0;
        return b;
    }
    else {
        for (var i=0; i < arrSorted.length; i++) {
            if (arrSorted[i] < num ) {
                var b = i+1;
            }
        }
        window.arrSorted = arrSorted;
        return b;
    }

}

getIndexToIns([5, 3, 20, 3], 5);
```

#### Java
```java
import java.util.*;

public class Algorithm {
    public static void main(String[] args) {

        List<Integer> param = Arrays.asList(2, 5, 10);

        int result = findPlace(param, 15);
        System.out.println(result);
    }

    private static int findPlace(List<Integer> list, int insert) {
        list.sort(Comparator.naturalOrder());
        int i = 0;
        for (Integer num:list) {
            if (insert <= num)
                break;
            else
                i++;
        }
        return i;
    }
}
```

#### Python
```python
def find_place(data, num):
    data.sort()
    i = 0
    for x in range(0, len(data)):
        if num <= data[x]:
            break
        else:
            i += 1
    return i

result = find_place([2, 5, 10], 15)
print(result)
```