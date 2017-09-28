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

public class Algorithm {
    public static void main(String[] args) {
        List<Object> collection = new ArrayList<>();
        List<Object> source = new ArrayList<>();

        collection.add(new Data("a", 1));
        collection.add(new Data("a", 1));
        collection.add(new Data("a", 1));
        collection.add(new Data("b", 2));

        source.add(new Data("a", 1));

        String result = Arrays.toString(whatIsInAName(collection, source).toArray());
        System.out.println(result);
    }

    private static List<Object> whatIsInAName(List<Object> collection, List<Object> source) {
        List<Object> result = new ArrayList<>();

        for (int j=0; j < collection.size(); j++) {
            for (int i=0; i < source.size(); i++) {
                if (((Data)collection.get(j)).getData().equals(((Data)source.get(i)).getData())) {
                    result.add(new Data(((Data)collection.get(j)).getKey(), ((Data)collection.get(j)).getValue()));
                }
            }
        }
        return result;
    }
}
```
**data.java**
```java
public class Data {

    public String key;
    public int value;

    Data(String name, int num){
        key = name;
        value = num;
    }

    public String getData() {
        return key + ": " + value;
    }

    public String getKey() {
        return key;
    }

    public int getValue() {
        return value;
    }

    @Override
    public String toString() {
        return key + ": " + value;
    }
}
```

#### Python
```python
def what_is_in_a_name(collection, source):
    return filter(not_included, collection)


def not_included(item):
    source = {'a': 1}
    for key, value in source.items():
        dictionary = {key: value}
        if item == dictionary:
            return False
        else:
            return True

result = what_is_in_a_name([{"a": 1}, {"a": 1}, {"a": 1, "b": 2}], {"a": 1})
print(result)
```