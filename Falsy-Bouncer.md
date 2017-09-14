Remove all falsy values from an array.

Falsy values in JavaScript:
* false
* null
* 0
* ""
* undefined
* NaN

Falsy values in Java:
* Object: false if null
* Collection: false if empty or null
* Maps: false if empty or null
* Boolean: false if false
* Iterators: false if there are no further elements
* Strings: non-empty are true
* Numbers: non-zero are true
* Float: non-null are true

Falsy values in Python:
* False: false
* None: false
* 0 : false
* “” : false
* empty containers: false

#### Javascript
```javascript
function bouncer(arr) {
    var newA = arr.filter(Boolean);
    return newA;
}

bouncer([7, "ate", "", false, 9]);
```

#### Java
```java
package com.example.helloworld;

import java.util.*;
import java.util.stream.Collectors;

public class HelloWorld {
    public static void main(String[] args) {

        List<Object> param = new ArrayList<>(Arrays.asList(7, "ate", "", false, 9));

        //convert ArrayList to string
        String result = falsyBouncer(param).stream().map(Object::toString).collect(Collectors.joining(", "));

        System.out.println(result);
    }

    private static ArrayList<Object> falsyBouncer(List<Object> arr) {

        ArrayList<Object> res = new ArrayList<>();

        for (Object item: arr) {

            //determine what exactly is in object
            if (item instanceof Integer)
                if ((int) item != 0) {
                    res.add(item);
                }
            else if (item instanceof String)
                System.out.println(item);
                if (item.toString().length() > 1) {
                    res.add(item);
                }
        }

        return res;
    }
}
```

#### Python
```python
def falsy_bouncer(data):
    return list(filter(None, data))

result = falsy_bouncer([7, "ate", "", False, 9])
print(result)
```
