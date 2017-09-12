Return true if the string in the first element of the array contains all of the letters of the string in the second element of the array.

For example, `["hello", "Hello"]`, should return true because all of the letters in the second string are present in the first, ignoring case.

The arguments `["hello", "hey"]` should return false because the string "hello" does not contain a "y".

Lastly, `["Alien", "line"]`, should return true because all of the letters in "line" are present in "Alien".

#### Javascript
```javascript
function mutation(arr) {
    var secondA = arr.slice(1).join("").toLowerCase();
    var firstA = arr.slice(0,1).join("").toLowerCase();
    window.secondA = secondA;
    window.firstA = firstA;

    for (var i=0; i < secondA.length; i++) {
        if (firstA.indexOf(secondA.charAt(i)) === -1 ) {
            return false;
        }
    }
    return true;
}

mutation(["hello", "hey"]);
```

#### Java
```java
public class Algorithm {
    public static void main(String[] args) {

        String[] param = {"Alien", "line"};
        boolean result = mutations(param);

        System.out.println(result);
    }

    private static boolean mutations(String[] arr) {

        //convert to lowercase strings
        String first = arr[0].toLowerCase();
        String second = arr[1].toLowerCase();

        for (int i=0; i<second.length(); i++) {
            if (first.indexOf(second.charAt(i)) == -1) {
                return false;
            }
        }
        return true;
    }
}
```

#### Python
```python
def mutations(arr):
    # convert to lowercase
    first = arr[0].lower()
    second = arr[1].lower()

    for i in range(0, len(second)):
        if first.find(second[i]) == -1:
            return False
    return True

result = mutations(["hello", "neo"])
print(result)
```