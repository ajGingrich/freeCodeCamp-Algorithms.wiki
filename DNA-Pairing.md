The DNA strand is missing the pairing element. Take each character, get its pair, and return the results as a 2d array.

[Base pairs](https://en.wikipedia.org/wiki/Base_pair) are a pair of AT and CG. Match the missing element to the provided character.

Return the provided character as the first element in each array.

For example, for the input GCG, return `[["G", "C"], ["C","G"],["G", "C"]]`

The character and its pair are paired up in an array, and all the arrays are grouped into one encapsulating array.

#### Javascript
```javascript

function pairElement(str) {
    var arr = str.split("");

    for (var i = arr.length; i >= 1; i--) {
        var letter = arr[i-1];
        switch (letter) {
            case ("C"):
                arr.splice(i, 0, "G");
                break;
            case ("G"):
                arr.splice(i, 0, "C");
                break;
            case ("A"):
                arr.splice(i, 0, "T");
                break;
            case ("T"):
                arr.splice(i, 0, "A");
                break;
        }

    }
    var j,k;
    var x = [];
    for (j = 0, k = 0; j < arr.length; j += 2, k++) {
        x[k] = arr.slice(j, j+2);
    }

    return x;

}

pairElement("GCG");
```

#### Java
```java
import java.util.*;

public class Algorithm {
    public static void main(String[] args) {
        ArrayList<Character[]> result = pairElement("TTGAG");
        for (Character[] array: result) {
            System.out.println(Arrays.toString(array));
        }
    }

    private static ArrayList<Character[]> pairElement(String strand) {
        ArrayList<Character[]> result = new ArrayList<>();

        //create a hash map with matching properties
        Map<Character, Character> dictionary = new HashMap<>();
        dictionary.put('G', 'C');
        dictionary.put('C', 'G');
        dictionary.put('A', 'T');
        dictionary.put('T', 'A');

        for (int c=0; c<strand.length(); c++) {
            Character[] pair = {strand.charAt(c), dictionary.get(strand.charAt(c))};
            result.add(pair);
        }
        return result;
    }
}
```

#### Python
```python
def pair_element(strand):
    dictionary = {'A': 'T', 'T': 'A', 'C': 'G', 'G': 'C'}
    res = []

    for c in strand:
        pair = [c, dictionary.get(c)]
        res.append(pair)
    return res

result = pair_element("TTGAG")
print(result)
```