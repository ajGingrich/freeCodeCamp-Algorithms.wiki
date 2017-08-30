Return an array consisting of the largest number from each provided sub-array. For simplicity, the provided array will contain exactly 4 sub-arrays.

Remember, you can iterate through an array with a simple for loop, and access each member with array syntax `arr[i]`.

#### Javascript
```javascript
function largestOfFour(arr) {
    var largest1 = 0;
    var largest2 = 0;
    var largest3 = 0;
    var largest4 = 0;
    for (var i=0; i < 4; i++) {
        if (arr[0][i] > largest1) {
            largest1 = arr[0][i];
        }
    }
    for (var i=0; i < 4; i++) {
        if (arr[1][i] > largest2) {
            largest2 = arr[1][i];
        }
    }
    for (var i=0; i < 4; i++) {
        if (arr[2][i] > largest3) {
            largest3 = arr[2][i];
        }
    }
    for (var i=0; i < 4; i++) {
        if (arr[3][i] > largest4) {
            largest4 = arr[3][i];
        }
    }
    var res = [largest1, largest2, largest3, largest4];
    return res;
}


largestOfFour([[4, 5, 1, 3], [13, 27, 18, 26], [32, 35, 37, 39], [1000, 1001, 857, 1]]);
```

#### Java

```java
import java.util.Arrays;

public class Algorithm {
    public static void main(String[] args) {

        int param[][] = {{13, 27, 18, 26}, {4, 5, 1, 3}, {32, 35, 37, 39}, {1000, 1001, 857, 1}};

        //convert to String to print for checking
        String result = Arrays.toString(largestOfFour(param));

        System.out.println(result);
    }

    private static int[] largestOfFour(int[][] arr) {

        //set initial maxes to 0
        int res[] = {0, 0, 0, 0};

        //set outside loop
        for (int i=0; i<arr.length; i++) {
            for (int j=0; j < arr[i].length; j++) {
                if (arr[i][j] > res[i]) {
                    res[i] = arr[i][j];
                }
            }
        }

        return res;
    }
}
```

#### Python
```python
def largest_of_four(arr):
    res = [0, 0, 0, 0]

    for i in range(0, len(arr)):
        for j in range(0, len(arr[i])):
            if arr[i][j] > res[i]:
                res[i] = arr[i][j]
    return res

result = largest_of_four([[4, 9, 1, 3], [13, 35, 18, 26], [32, 35, 97, 39], [1000000, 1001, 857, 1]])
print(result)
```