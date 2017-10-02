Check if a value is classified as a boolean primitive. Return true or false.

Boolean primitives are true and false.

#### Javascript
```javascript
function booWho(bool) {
    if (bool === true || bool === false) {
        return true;
    }
    else {
        return false;
    }
}
booWho(false);
```

#### Java
```java
public class Algorithm {
    public static void main(String[] args) {
        boolean result = booWho(false);
        System.out.println(result);
    }

    private static boolean booWho(boolean bool) {
        return bool;
    }
}
```

#### Python
```python
def boo_who(val):
    if val is True or val is False:
        return True
    else:
        return False

result = boo_who([1, 2, 3])
print(result)
```