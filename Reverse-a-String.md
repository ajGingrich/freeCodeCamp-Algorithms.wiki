Reverse the provided string.

You may need to turn the string into an array before you can reverse it.

Your result must be a string.

#### Javascript
```javascript
function reverseString(str) {
    str = str.split("").reverse().join("");
    return str;
}

reverseString('The lazy dog jumped over the quick brown fox');
```

#### Java
```java
public class ReverseString {
    public static void main(String[] args) {

        String spam = reverseString("The lazy dog jumped over the quick brown fox");
        System.out.println(spam);
    }

    public static String reverseString(String foo) {

        //split into character array
        char[] arr = foo.toCharArray();

        //make a new character array to assign values
        char[] bar = new char[arr.length];

        //reverse
        for (int i=arr.length-1; i>=0; i--) {
            bar[i] = arr[arr.length-1-i];
        }

        //join back into string and return
        return new String(bar);
    }
}
```
#### Python

```python
def reverse_string(string):
    # strings are already arrays of characters in Python
    # use array method to reverse it
    return string[::-1]

new = reverse_string('The lazy dog jumped over the quick brown fox')
print(new)
```

