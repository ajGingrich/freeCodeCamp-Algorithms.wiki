Translate the provided string to pig latin.

[Pig Latin](http://en.wikipedia.org/wiki/Pig_Latin) takes the first consonant (or consonant cluster) of an English word, moves it to the end of the word and suffixes an "ay".

If a word begins with a vowel you just add "way" to the end.

Input strings are guaranteed to be English words in all lowercase.

#### Javascript
```javascript
function translatePigLatin(str) {
    var arr = str.split("");
    var vowels = ["a", "e", "i", "o", "u"];
    var vindex = [];

    for (var i=0; i < vowels.length; i++) {
        if (arr.indexOf(vowels[i]) != -1) {
            vindex.push(arr.indexOf(vowels[i]));
        }
    }

    var firstVowel = Math.min(/*...vindex*/);
    if (firstVowel == 0) {
        str = str + "way";
    }
    else {
        str = str.slice(firstVowel, str.length) + str.slice(0, firstVowel) + "ay";
    }
    return str;
}

translatePigLatin("consonant");
```

#### Java
```java
public class HelloWorld {
    public static void main(String[] args) {
        String result = pigLatin("eight");
        System.out.println(result);
    }

    private static String pigLatin(String word) {

        String vowels = "aeiou";
        // determine first vowel
        int first = 0;
        for (int i=0; i<word.length(); i++) {
            if (vowels.indexOf(word.charAt(i)) != -1) {
                first = i;
                break;
            }
        }

        if (first == 0) {
            word += "way";
        } else {
            word = word.substring(first) + word.substring(0, first) + "ay";
        }
        return word;
    }
}
```

#### Python
```python
def pig_latin(word):
    vowels = 'aeiou'
    first = 0

    for c in range(0, len(word)):
        if word[c] in vowels:
            first = c
            break

    if first == 0:
        word += "way"
    else:
        word = word[first:] + word[0:first] + "ay"

    return word

result = pig_latin("california")
print(result)
```