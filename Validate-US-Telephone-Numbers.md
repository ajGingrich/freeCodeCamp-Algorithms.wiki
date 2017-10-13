Return true if the passed string is a valid US phone number.

The user may fill out the form field any way they choose as long as it is a valid US number. The following are examples of valid formats for US numbers (refer to the tests below for other variants):

    555-555-5555
    (555)555-5555
    (555) 555-5555
    555 555 5555
    5555555555
    1 555 555 5555

For this challenge you will be presented with a string such as `800-692-7753` or `8oo-six427676;laskdjf`. Your job is to validate or reject the US phone number based on any combination of the formats provided above. The area code is required. If the country code is provided, you must confirm that the country code is 1. Return true if the string is a valid US phone number; otherwise return false.

```javascript
function telephoneCheck(str) {
    // Good luck!
    var arr = str.split('');
    var regEx = /^\d|\(|\)|-|\s/;
    //check if number has characters that are not number -, or (

    for (var k=0; k<arr.length; k++) {
        if (!regEx.test(arr[k])) {
            return false;
        }
    }
    //hyphens
    var hyphenTrue;
    var hyphenEx = /-/;
    for (var z=0; z<arr.length; z++) {
        if (hyphenEx.test(arr[z])) {
            hyphenTrue = true;
        }
    }
    var oneH = /\d\d\d-\d\d\d\d/;
    //var twoH = /\d\d\d-\d\d\d-\d\d\d\d/;
    if (hyphenTrue) {
        str = arr.join('');
        console.log(str);
        if (!oneH.test(str) || str[0] == '-') {
            return false;
        }
    }

    //Remove all hyphens ----check it out
    arr = str.replace(/[^0-9\(|\)]/g, '').split('');

    //Convert to numbers
    var parse = function() {
        for (var i=0; i<arr.length; i++) {
            arr[i] = parseInt(arr[i], 10);
        }
    };
    parse();

    console.log(arr.length);
    console.log(arr);
    //check if they are actually numbers
    if (arr.length == 10) {
        return true;
    }
    else if (arr.length == 11 && arr[0] == 1) {
        return true;
    }
    else if (arr.length == 12 && (isNaN(arr[0])) && (isNaN(arr[4]))) {
        return true;
    }
    else if (arr.length == 13 && (isNaN(arr[1])) && (isNaN(arr[5])) && arr[0] == 1) {
        return true;
    }
    else {
        return false;
    }
}
```

#### Java
```java
import java.util.regex.*;

public class Algorithm {

    public static void main(String[] args) {

        boolean res = telephoneCheck("1(555)555-5555");
        System.out.println(res);
    }

    private static boolean telephoneCheck(String num) {

        // make sure doesn't have non number, -, (, )
        Pattern p = Pattern.compile("[^\\d-\\s\\(\\)]");
        Matcher m = p.matcher(num);
        if (m.find()) return false;

        //replace spaces
        Pattern space = Pattern.compile("\\s");
        Matcher s = space.matcher(num);
        num = s.replaceAll("");


        //check if has hyphens and are in right place
        Pattern hyphen = Pattern.compile("-");
        Matcher h = hyphen.matcher(num);

        if (h.find()) {
            if (num.charAt(0) == '-') return false;
            Pattern h1 = Pattern.compile("\\d\\d\\d-\\d\\d\\d\\d");
            Matcher hMatch1 = h1.matcher(num);
            if (!hMatch1.find()) return false;

            //remove hyphen
            num = h.replaceAll("");
        }

        //check parenthesis and spaces are in right place
        if (num.length() == 10) return true;
        if (num.length() == 11 && num.charAt(0) == '1') return true;
        if (num.length() == 12 && num.charAt(0) == '(' && num.charAt(4) == ')') return true;
        if (num.length() == 13 && num.charAt(0) == '1' && num.charAt(1) == '(' && num.charAt(5) == ')') return true;

        return false;
    }
}
```

#### Python
```python
import re


def telephone_check(num):

    # make sure doesn't have non number, -, (, )
    p = re.compile('[^\d\-\s\(\)]')
    if re.search(p, num):
        return False

    # replace spaces
    num = re.sub('\s', '', num)

    if '-' in num:
        if num[0] == '-':
            return False

        h = re.compile('\d\d\d\-\d\d\d\d')
        if not re.search(h, num):
            return False

        # remove hyphens
        num = re.sub('-', '', num)

    if len(num) == 10:
        return True
    if len(num) == 11 and num[0] == '1':
        return True
    if len(num) == 12 and num[0] == '(' and num[4] == ')':
        return True
    if len(num) == 13 and num[0] == '1' and num[1] == '(' and num[5] == ')':
        return True

    return False


result = telephone_check("1 456 789 4444")
print(result)
```