One of the simplest and most widely known `ciphers` is a `Caesar cipher`, also known as a `shift cipher`. In a `shift cipher` the meanings of the letters are shifted by some set amount.

A common modern use is the [ROT13](https://en.wikipedia.org/wiki/ROT13) cipher, where the values of the letters are shifted by 13 places. Thus 'A' ↔ 'N', 'B' ↔ 'O' and so on.

Write a function which takes a [ROT13](https://en.wikipedia.org/wiki/ROT13) encoded string as input and returns a decoded string.

All letters will be uppercase. Do not transform any non-alphabetic character (i.e. spaces, punctuation), but do pass them on.

#### Javascript
```javascript
function rot13(str) { // LBH QVQ VG!
    var arrayStr = [];
    var resUTF = [];

    for (var i=0; i < str.length; i++) {
        arrayStr[i] = str.charCodeAt(i);
    }
    for (var j=0; j < str.length; j++) {
        if (arrayStr[j] >= 65 && arrayStr[j] <= 77) {
            resUTF[j] = arrayStr[j] + 13;
        }
        else if (arrayStr[j] > 77 && arrayStr[j] < 91) {
            resUTF[j] = arrayStr[j] - 13;
        }
        else {
            resUTF[j] = arrayStr[j];
        }
    }
    window.arrayStr = arrayStr;
    window.resUTF = resUTF;
    var res = String.fromCharCode.apply(String, resUTF);
    return res;
}

// Change the inputs below to test
rot13("SERR PBQR PNZC");
```

#### Java
```java
package com.example.helloworld;

import java.util.*;

public class Algorithm {
    public static void main(String[] args) {
        String result = caesarsCipher("SERR YBIR?");
        System.out.println(result);
    }

    private static String caesarsCipher(String code) {
        char[] arr = code.toCharArray();
        char[] res = new char[code.length()];

        for (int i=0; i<arr.length; i++) {
            if (Character.isLetter(arr[i])) {
                if (Character.codePointAt(arr, i) >=65 && Character.codePointAt(arr, i) <=77) {
                    res[i] = (char) (Character.codePointAt(arr, i) + 13);
                } else if (Character.codePointAt(arr, i) >77 && Character.codePointAt(arr, i) <=91) {
                    res[i] = (char) (Character.codePointAt(arr, i) - 13);
                }
            } else {
                res[i] = (char) Character.codePointAt(arr, i);
            }
        }
        return new String(res);
    }
}
```

#### Python
```python
def caesers_cipher(string):
    res = ""
    for x in range(0, len(string)):
        c = string[x]
        if c.isalpha():
            if ord(c) >= 65 and ord(c) <= 77:
                res += chr(ord(c) + 13)
            else:
                res += chr(ord(c) - 13)
        else:
            res += c
    return res

result = caesers_cipher('SERR CVMMN!')
print(result)
```