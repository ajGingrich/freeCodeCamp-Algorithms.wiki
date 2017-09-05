Repeat a given string (first argument) `num` times (second argument). Return an empty string if `num` is not a positive number.

#### Javascript
```javascript
function repeatStringNumTimes(str, num) {
    var a = "";
    if (num < 0) {
        return a;
    } else {
        for (var i=0; i < num; i++) {
            a += str;
        }
        return(a);
    }
}

repeatStringNumTimes("abc", 3);
```

#### Java
```java
public class Algorithm {
    public static void main(String[] args) {

        String result = confirmEnding("abc", 4);
        System.out.println(result);
    }

    private static String confirmEnding(String str, int num) {

        //check if string is not a positive integer
        if (num <= 0) {
            return "";
        } else {
            String res = "";
            for (int i=0; i<num; i++) {
                res += str;
            }
            return res;
        }
    }
}
```

#### Python
```python
def repeat_string(str, num):
    if num <= 0:
        return ""
    else:
        res = ""
        for i in range(0, num):
            res += str
        return res

result = repeat_string("*", -5)
print(result)
```
