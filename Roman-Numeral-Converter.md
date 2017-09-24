Convert the given number into a roman numeral.

All **roman numerals** answers should be provided in upper-case.

#### Javascript
```javascript
function convertToRoman(num) {
    var roman = [];
    var numbers = ["I", "II", "III", "IV", "V", "VI", "VII", "VIII", "IX", "X", "XX", "XXX", "XL",
        "L", "LX", "LXX", "LXXX", "XC", "C", "CC", "CCC", "CD", "D", "DC", "DCC", "DCCC",
        "CM"];
    var thousands = (Math.floor(num/1000)*1000);
    for (var i=0; i < thousands; i += 1000) {
        roman.push("M");
    }

    var hundreds = (Math.floor(((num-thousands)/100))*100);
    if (hundreds != 0) {
        roman.push(numbers[17+(hundreds/100)]);
    }

    var tens = (Math.floor(((num-thousands-hundreds)/10))*10);
    if (tens != 0) {
        roman.push(numbers[8 + (tens/10)]);
    }

    var ones = Math.floor(num-thousands-hundreds-tens);
    if (ones != 0 ) {
        roman.push(numbers[ones-1]);
    }

    var romanStr = roman.join("");
    return romanStr;
}

convertToRoman(500);
```

#### Java
```java
public class Algorithm {
    public static void main(String[] args) {

        String result = convertToRoman(3999);
        System.out.println(result);
    }

    private static String convertToRoman(int num) {
        String res = "";
        String[] romans = {"I", "II", "III", "IV", "V", "VI", "VII", "VIII", "IX", "X", "XX", "XXX", "XL",
        "L", "LX", "LXX", "LXXX", "XC", "C", "CC", "CCC", "CD", "D", "DC", "DCC", "DCCC", "CM"};

        //get thousands, hundreds, tens and ones,
        int thousands = (num/1000)*1000;
        int hundreds = ((num-thousands)/100)*100;
        int tens = ((num-thousands-hundreds)/10)*10;
        int ones = num-thousands-hundreds-tens;

        if (thousands != 0) {
            for (int i=0; i<thousands; i += 1000) {
                res += "M";
            }
        }

        if (hundreds != 0) res += romans[(hundreds/100)+ 17];
        if (tens != 0) res += romans[(tens/10)+8];
        if (ones != 0) res += romans[ones-1];

        return res;
    }
}
```

#### Python
```python
def convert_to_roman(num):
    res = ""
    romans = ["I", "II", "III", "IV", "V", "VI", "VII", "VIII", "IX", "X", "XX", "XXX", "XL",
              "L", "LX", "LXX", "LXXX", "XC", "C", "CC", "CCC", "CD", "D", "DC", "DCC", "DCCC",
              "CM"]

    # get thousands, hundreds, tens and ones
    thousands = (num/1000)*1000
    hundreds = ((num-thousands)/100)*100
    tens = ((num-thousands-hundreds)/10)*10
    ones = num-thousands-hundreds-tens

    if thousands is not 0:
        for x in range(0, thousands, 1000):
            res += 'M'

    if hundreds is not 0:
        res += romans[(hundreds/100)+17]
    if tens is not 0:
        res += romans[(tens/10)+8]
    if ones is not 0:
        res += romans[ones-1]

    return res

result = convert_to_roman(649)
print(result)
```