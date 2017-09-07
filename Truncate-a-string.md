Truncate a string (first argument) if it is longer than the given maximum string length (second argument). Return the truncated string with a `...` ending.

Note that inserting the three dots to the end will add to the string length.

However, if the given maximum string length `num` is less than or equal to 3, then the addition of the three dots does not add to the string length in determining the truncated string.

#### Javascript
```javascript
function truncateString(str, num) {
    if (str.length > num) {
        if (num <= 3) {
            var a = str.slice(0, num) + "...";
          return a;
        }
        else {
            a = str.slice(0,num-3) + "...";
            return a;
        }

    }
    else {
        a = str;
        return a;
    }
}

truncateString("A-tisket a-tasket A green and yellow basket", 11);
```

#### Java
```java
public class HelloWorld {
    public static void main(String[] args) {

        String result = truncateString("Peter Piper picked a peck of pickled peppers", 2);
        System.out.println(result);
    }

    private static String truncateString(String str, int num) {
        if (num <= 3) {
            return str.substring(0, num) + "...";
        } else if (num < str.length()){
            return str.substring(0, num-3) + "...";
        } else {
            return str;
        }
    }
}
```

#### Python
```python
def truncate_string(string, num):
    if num <= 3:
        return string[:num] + "..."
    elif num < len(string):
        return string[:num-3] + "..."
    else:
        return string

result = truncate_string("Peter Piper picked a peck of pickled peppers", 14)
print(result)
```