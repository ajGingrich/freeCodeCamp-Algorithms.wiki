Compare two arrays and return a new array with any items only found in one of the two given arrays, but not both. In other words, return the symmetric difference of the two arrays.

#### Javascript
```javascript
function diffArray(arr1, arr2) {
    var x = [];
    var y = [];


    for (var i=0; i <arr2.length; i++) {
        if (arr1.indexOf(arr2[i]) == -1) {
            x.push(arr2[i]);
        }
    }
    for (var j=0; j <arr1.length; j++) {
        if (arr2.indexOf(arr1[j]) == -1) {
            y.push(arr1[j]);
        }
    }
    var newArray = y.concat(x);
    return newArray;
}

//diffArray([1, 2, 3, 5], [1, 2, 3, 4, 5]);
diffArray([1, "calf", 3, "piglet"], [1, "calf", 3, 4]);
```

#### Java
```java
public class HelloWorld {
    public static void main(String[] args) {

        ArrayList<Integer> first = new ArrayList<>(Arrays.asList(1, 55, 2, 3, 8, 5));
        ArrayList<Integer> second = new ArrayList<>(Arrays.asList(17, 1, 2, 3, 4, 5, 22));

        String result = Arrays.toString(diffArray(first, second).toArray());
        System.out.println(result);
    }

    private static ArrayList<Integer> diffArray(ArrayList<Integer> firstArray, ArrayList<Integer> secondArray) {
        ArrayList<Integer> res = new ArrayList<>();

        diffOne(firstArray, secondArray, res);
        diffOne(secondArray, firstArray, res);

        return res;
    }

    private static void diffOne(ArrayList<Integer> firstArray, ArrayList<Integer> secondArray, ArrayList<Integer> res) {
        for (int num:firstArray)
            if (!secondArray.contains(num))
                res.add(num);
    }
}
```

#### Python
```python
def diff_arrays(first, second):
    res = []
    diff_one(first, second, res)
    diff_one(second, first, res)
    return res


def diff_one(first, second, res):
    for item in first:
        if item not in second:
            res.append(item)

result = diff_arrays([1, "calf", 3, "piglet"], [1, "calf", 3, 4])
print(result)
```