Make a function that looks through an array of objects (first argument) and returns an array of all objects that have matching property and value pairs (second argument). Each property and value pair of the source object has to be present in the object from the collection if it is to be included in the returned array.

For example, if the first argument is `[{ first: "Romeo", last: "Montague" }, { first: "Mercutio", last: null }, { first: "Tybalt", last: "Capulet" }]`, and the second argument is `{ last: "Capulet" }`, then you must return the third object from the array (the first argument), because it contains the property and its value, that was passed on as the second argument.

#### Javascript
```javascript

// Wherefore are though
function whatIsInAName(collection, source) {
    var arr = collection.filter(function(item) {
        for (var i in source) {
            if (source[i] != item[i]) {
                return false;
            }
        }
        return true;
    });
    return arr;
}

whatIsInAName([{ "a": 1 }, { "a": 1 }, { "a": 1, "b": 2 }], { "a": 1 });
```

#### Java
```java
import java.util.*;

public class HelloWorld {

    public static void main(String[] args) {

        //create collection of List of Hashmaps
        List<Map<String, String>> param = new ArrayList<>();

        //add to res
        Map<String, String> a = new HashMap<>();
        a.put("a", "1");
        a.put("b", "2");
        param.add(a);

        Map<String, String> b = new HashMap<>();
        b.put("a", "1");
        param.add(b);

        Map<String, String> c = new HashMap<>();
        c.put("a", "1");
        c.put("b", "2");
        c.put("c", "2");
        param.add(c);

        //create source
        Map<String, String> source = new HashMap<>();
        source.put("a", "1");
        source.put("c", "2");

        String res = Arrays.deepToString(whatIsInAName(param, source).toArray());
        System.out.println(res);
    }

    private static List<Map<String, String>> whatIsInAName(List<Map<String, String>> collection, Map<String, String> source) {
        List<Map<String, String>> res = new ArrayList<>();

        for (Map<String, String> map: collection) {
            boolean hasAll = true;
            for (Map.Entry<String, String> entry : source.entrySet()) {
                String key = entry.getKey();
                Object value = entry.getValue();

                if (map.containsKey(key)) {
                    if (!map.get(key).equals(value)) {
                        hasAll = false;
                    }
                } else {
                    hasAll = false;
                }
            }
            if (hasAll) res.add(map);
        }
        return res;
    }
}
```

#### Python
```python
def what_is_in_a_name(collection, source):
    res = collection[:]
    for i in range(len(source)):
        key, value = source.items()[i]
        res = filter(lambda x: key in x and value == x[key], res)
    return res

result = what_is_in_a_name([{"a": 1, "b": 2}, {"a": 1}, {"a": 1, "b": 2, "c": 2}], {"a": 1, "c": 2})
print(result)
```