Find the missing letter in the passed letter range and return it.

If all letters are present in the range, return `undefined`.

#### Javascript
```javascript
function fearNotLetter(str) {
    var arr = str.split("");

    //convert to numbers
    for (var i =0; i < arr.length; i++) {
        arr[i] = arr[i].charCodeAt(0);
    }

    //check which is missing
    for (var j=0; j < arr.length-1; j++) {
        if (arr[j+1] - arr[j] != 1) {
            var miss = arr[j] + 1;
            console.log(miss);
        }
    }

    //return number
    if (miss > 0) {
        var x = String.fromCharCode(miss);
        return x;
    }

}
fearNotLetter("bcd");
```

#### Java
```java
public class Algorithm {
    public static void main(String[] args) {
        char result = missingLetters("abcdefhij");
        System.out.println(result);
    }

    private static char missingLetters(String range) {
        //set to 'null' character value
        char res = Character.MIN_VALUE;
        
        for (int c=1; c<range.length(); c++) {
            if ((int)range.charAt(c) != (int)range.charAt(c-1)+1) {
                res = (char)((int)range.charAt(c)-1);
                break;
            }
        }
        return res;
    }
}
```

#### Python
```python
def missing_letter(string):
    for c in range(1, len(string)):
        if ord(string[c]) != ord(string[c-1])+1:
            return chr(ord(string[c])-1)
    return None

result = missing_letter("abcde")
print(result)
```