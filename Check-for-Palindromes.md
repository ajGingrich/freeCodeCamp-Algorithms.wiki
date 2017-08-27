Return `true` if the given string is a palindrome. Otherwise, return `false`.

A `palindrome` is a word or sentence that's spelled the same way both forward and backward, ignoring punctuation, case, and spacing.

Note
You'll need to remove all non-alphanumeric characters (punctuation, spaces and symbols) and turn everything lower case in order to check for palindromes.

We'll pass strings with varying formats, such as `"racecar"`, `"RaceCar"`, and `"race CAR"` among others.

We'll also pass strings with special symbols, such as `"2A3*3a2"`, `"2A3 3a2"`, and `"2_A3*3#A2"`.

#### Javascript
```javascript
function palindrome(str) {
    var smallS = str.toLowerCase().replace(/\W/g, "").replace(/_/g, "");
    var backwards = smallS.split("").reverse().join("");
    if (backwards === smallS) {
        return true;
    }
    else {
        return false;
    }
}
```

#### Java
```java
public class Algorithm {
    public static void main(String[] args) {

        boolean result = checkPalindrome("race car");
        System.out.println(result);
    }

    private static boolean checkPalindrome(String str) {

        //remove all extraneous characters and convert to lowercase
        String trim = str.replaceAll("[^0-9a-zA-z]", "").toLowerCase();

        //reverse it
        char[] arr = trim.toCharArray();
        char[] bar = new char[arr.length];

        for (int i = arr.length - 1; i >= 0; i--) {
            bar[i] = arr[arr.length - 1 - i];
        }
        String reversed = new String(bar);

        //check if reverse is equal to original for a palindrome.
        if (Objects.equals(trim, reversed)) {
            return true;
        }
        return false;
    }
}
```

#### Python
```python
def check_palindrome(string):
    # import regex
    import re

    # remove all non-alphanumeric characters and turn lowercase
    regex = re.compile('[^0-9a-zA-z]')
    trim = regex.sub('', string).lower()

    # reverse it
    reverse = trim[::-1]

    # return true if they match
    if trim == reverse:
        return True
    else:
        return False

result = check_palindrome("A man, a plan, a canal. Panama")
print(result)
```
