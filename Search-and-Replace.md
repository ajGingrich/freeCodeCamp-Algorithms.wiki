Perform a search and replace on the sentence using the arguments provided and return the new sentence.

First argument is the sentence to perform the search and replace on.

Second argument is the word that you will be replacing (before).

Third argument is what you will be replacing the second argument with (after).

**NOTE:** Preserve the case of the original word when you are replacing it. For example if you mean to replace the word "Book" with the word "dog", it should be replaced as "Dog"

#### Javascript
```javascript
function myReplace(str, before, after) {
    var arr = str.split(" ");
    if (before[0] === before[0].toUpperCase()) {
        after = after[0].toUpperCase() + after.slice(1, after.length);
    }
    for (var i=0; i < arr.length; i++) {
        if (arr[i] == before) {
            arr[i] = after;
        }
    }
    str = arr.join(" ");
    return str;
}

myReplace("A quick brown fox jumped over the lazy dog", "jumped", "leaped");
```

#### Java
```java
public class Algorithm {
    public static void main(String[] args) {
        String result = searchReplace("A quick brown fox jumped over the lazy dog", "jumped", "leaped");
        System.out.println(result);
    }

    private static String searchReplace(String sentence, String search, String replace) {

        String[] words = sentence.split("\\s+");

        //use a StringJoiner
        StringJoiner joiner = new StringJoiner(" ");

        for (String word: words) {
            if (word.equals(search)) {
                if (Character.isUpperCase(word.charAt(0))) {
                    joiner.add(replace.substring(0, 1).toUpperCase() + replace.substring(1).toLowerCase());
                } else {
                    joiner.add(replace);
                }
            } else {
                joiner.add(word);
            }
        }
        return joiner.toString();
    }
}
```

#### Python
```python
def search_replace(sentence, search, replace):
    words = sentence.split(' ')

    for i in range(0, len(words)):
        if words[i] == search:
            if words[i][0].isupper():
                words[i] = replace[0:1].upper() + replace[1:].lower()
            else:
                words[i] = replace
    return ' '.join(words)

result = search_replace("His name is Tom", "Tom", "john")
print(result)
```