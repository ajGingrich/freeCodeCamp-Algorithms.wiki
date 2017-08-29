Return the provided string with the first letter of each word capitalized. Make sure the rest of the word is in lower case.

For the purpose of this exercise, you should also capitalize connecting words like "the" and "of".

#### Javascript
```javascript
function titleCase(str) {
    var a = str.toLowerCase().split(" ");
    for (var i=0; i < a.length; i++) {
        a[i] = a[i].charAt(0).toUpperCase() + a[i].slice(1, a[i].length+1);
    }
    a = a.join(" ");
    return a;
}
```
#### Java
```java
public class Algorithm {
    public static void main(String[] args) {
        String result = titleCase("sHoRt AnD sToUt");
        System.out.println(result);
    }

    private static String titleCase(String str) {

        //make string array
        String[] split = str.split(" ");

        //make new array for the results
        String[] result = new String[split.length];

        //use a StringJoiner
        StringJoiner joiner = new StringJoiner(" ");

        //upper case first letter, add rest of string and add to string joiner
        for (int i=0; i<split.length; i++) {
            result[i] = split[i].substring(0,1).toUpperCase() + split[i].substring(1).toLowerCase();
            joiner.add(result[i]);
        }

        return joiner.toString();
    }
}
```

#### Python
```python
def title_case(string):

    # split string into list
    arr = string.split(' ')

    # make new list for storing
    res = []

    for word in arr:
        res.append(word[0:1].upper() + word[1:].lower())

    # join back into string an return
    return ' '.join(res)


result = title_case("HERE IS MY HANDLE HERE IS MY SPOUT")
print(result)
```