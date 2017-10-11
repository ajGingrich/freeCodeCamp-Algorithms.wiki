Check if the predicate (second argument) is truthy on all elements of a collection (first argument).

Remember, you can access object properties through either dot notation or [] notation.

#### Javascript
```javascript
function truthCheck(collection, pre) {
    for (var i=0; i < collection.length; i++) {
        if (!collection[i][pre]) {
            console.log(collection[i][pre]);
            return false;
        }
    }
    return true;
}
```

#### Java
```java
import java.util.*;

public class Algorithm {

    public static void main(String[] args) {

        ArrayList<Map<String, String>> param = new ArrayList<>();

        param.add(createMap("user", "Tinky-Winky", "sex", "male"));
        param.add(createMap("user", "Dipsy", "sex", "male"));
        param.add(createMap("user", "Laa-Laa", "sex", "female"));
        param.add(createMap("user", "Po", "sex", "female"));

        boolean res = truthCheck(param, "sex");
        System.out.println(res);
    }

    private static boolean truthCheck(ArrayList<Map<String, String>> data, String pre) {

        for (Map<String, String> obj: data) {
            //can't evaulate a string to truthy in Java
            if (!Boolean.parseBoolean(obj.get(pre))) {
                return false;
            }
        }
        return true;
    }

    private static Map<String, String> createMap(String firstKey, String firstValue, String secondKey, String secondValue)
 {
        Map<String,String> myMap = new HashMap<String,String>();
        myMap.put(firstKey, firstValue);
        myMap.put(secondKey, secondValue);
        return myMap;
    }
}
```

#### Python
```python
def truth_check(data, pre):
    for user in data:
        if pre not in user:
            return False
        if not user[pre]:
            return False
    return True


result = truth_check([{"user": "Tinky-Winky", "sex": "male"}, {"user": "Dipsy", "sex": "male"}, 
                      {"user": "Laa-Laa", "sex": "female"}, {"user": "Po", "sex": "female"}], "sex")
print(result)
```