Create a function that takes two or more arrays and returns an array of the `symmetric difference` (`△` or `⊕`) of the provided arrays.

Given two sets (for example set `A = {1, 2, 3}` and set `B = {2, 3, 4}`), the mathematical term "symmetric difference" of two sets is the set of elements which are in either of the two sets, but not in both (`A △ B = C = {1, 4}`). For every additional symmetric difference you take (say on a set `D = {2, 3}`), you should get the set with elements which are in either of the two the sets but not both (`C △ D = {1, 4} △ {2, 3} = {1, 2, 3, 4}`).

#### Javascript
```javascript
function sym(placeholder) {
    //turn args into array
    var args =Array.prototype.slice.call(arguments);

    //find symmetric difference in between two arrays
    var sDiff = function(arr1, arr2) {
        var arrDiff = [];
        for (var i=0; i<arr1.length; i++) {
            if (arr2.indexOf(arr1[i]) == -1 ) {
                arrDiff.push(arr1[i]);
            }
        }
        for (var j=0; j<arr2.length; j++) {
            if (arr1.indexOf(arr2[j]) == -1 ) {
                arrDiff.push(arr2[j]);
            }
        }
        arrDiff.sort(function(a,b) {
            return a-b;
        });
        return arrDiff;
    };

    //reduce array using symmetric
    var answer = args.reduce(sDiff);

    //filter duplicate results
    answer = answer.filter(function(item, pos, self){
        return self.indexOf(item) == pos;
    });


    return answer;
}
```

#### Java
```java
import java.util.*;

public class HelloWorld {

    public static void main(String[] args) {

        Integer[] param1  = {3, 3, 3, 2, 5};
        Integer[] param2  = {2, 1, 5, 7};
        Integer[] param3  = {3, 4, 6, 6};
        Integer[] param4  = {1, 2, 3};
        Integer[] param5  = {5, 3, 9, 8};
        Integer[] param6  = {1};

        String res = Arrays.toString(sym(param1, param2, param3, param4, param5, param6));
        System.out.println(res);
    }

    private static Integer[] sym(Integer[] ...args) {
        Integer[] result = diff(args[0], args[1]);

        for (int i=2; i<args.length; i++) {
            result = diff(result, args[i]);
        }

        Arrays.sort(result);
        return result;
    }

    private static Integer[] diff(Integer[] arr1, Integer[] arr2) {
        ArrayList<Integer> res = new ArrayList<>();

        for (Integer i: arr1) {
            if (!Arrays.asList(arr2).contains(i) && !res.contains(i)) {
                res.add(i);
            }
        }
        for (int j: arr2) {
            if (!Arrays.asList(arr1).contains(j) && !res.contains(j)) {
                res.add(j);
            }
        }

        //convert ArrayList back to array
        Integer[] arr = new Integer[res.size()];
        for (int k=0; k<res.size(); k++) {
            arr[k] = res.get(k);
        }
        return arr;
    }
}
```

#### Python
```python
def sym(*kwargs):
    res = diff(kwargs[0], kwargs[1])

    for i in range(2, len(kwargs)):
        res = diff(res, kwargs[i])

    res.sort()
    return res


def diff(arr1, arr2):
    res = []

    for item in arr1:
        if item not in arr2 and item not in res:
            res.append(item)

    for num in arr2:
        if num not in arr1 and num not in res:
            res.append(num)

    return res

result = sym([1, 1, 2, 5], [2, 2, 3, 5], [3, 4, 5, 5])
print(result)
```