Convert a string to spinal case. Spinal case is all-lowercase-words-joined-by-dashes.

#### Javascript
```javascript
function spinalCase(str) {
    str = str.replace(/([a-z])([A-Z])/g, "$1 $2" ).toLowerCase().replace(/\W/g, "-").replace(/_/g, "-");
    return str;
}
spinalCase("thisIsSpinalTap");
```

#### Java
```java
import java.util.*;

public class Algorithm {
    public static void main(String[] args) {

        String result = spinalCase("AllThe-small Things");
        System.out.println(result);
    }

    private static String spinalCase(String sentence) {
        String[] words = sentence.split("\\s+|_|(?=[A-Z])");

        //use a StringJoiner
        StringJoiner joiner = new StringJoiner("-");

        for (String word: words) {
            joiner.add(word.toLowerCase());
        }

        return joiner.toString();
    }
}
```

#### Python
```python
import re


def spinal_case(sentence):
    # deciphers thisType into array
    words = re.findall('[a-zA-Z][^A-Z]*', sentence)
    final = []

    for word in words:
        spaces = re.split('\s+|_', word)
        for palabra in spaces:
            if palabra != '':
                final.append(palabra.lower())

    return "-".join(final)

result = spinal_case('AllThe-small Things')
print(result)
```