Return the length of the longest word in the provided sentence.

Your response should be a number.

```javascript
function findLongestWord(str) {
    var a = str.split(" ");
    var longest = 0;
    for (var i=0; i < a.length; i++) {
        if (a[i].length > longest ) {
            longest = a[i].length;
        }
    }
    return longest;
}
```

#### Java
```java
public class Algorithm {
    public static void main(String[] args) {

        int result = longestWord("What is the average airspeed velocity of an unladen swallow");
        System.out.println(result);
    }

    private static int longestWord(String str) {

        //make character array
        String[] split = str.split(" ");
        int longest = 0;

        //use a for each loop
        for (String word : split) {
            if (word.length() > longest) {
                longest = word.length();
            }
        }

        return longest;
    }
}
```

#### Python
```python
def longest_word(string):

    longest = 0
    # split string into array
    arr = string.split(' ')
    for word in arr:
        if len(word) > longest:
            longest = len(word)

    return longest

result = longest_word("What if we try a super-long word such as otorhinolaryngology")
print(result)
```