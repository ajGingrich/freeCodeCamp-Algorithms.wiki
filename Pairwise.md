Given an array `arr`, find element pairs whose sum equal the second argument `arg` and return the sum of their indices.

If multiple pairs are possible that have the same numeric elements but different indices, return the smallest sum of indices. Once an element has been used, it cannot be reused to pair with another.

For example `pairwise([7, 9, 11, 13, 15], 20)` returns `6`. The pairs that sum to 20 are `[7, 13]` and `[9, 11]`. We can then write out the array with their indices and values.

| Index        | 0           | 1  | 2 | 3 | 4 |
| :-------------: |:-------------:| :-----:| :-----:| :-----:| :-----:|
| Value      | 7 | 9 | 11 | 13 | 15 |

Below we'll take their corresponding indices and add them.

1. 7 + 13 = 20 → Indices 0 + 3 = 3
2. 9 + 11 = 20 → Indices 1 + 2 = 3
3. 3 + 3 = 6 → Return `6`

#### Javascript
```javascript
var sum = 0;
var index = 0;

function pairwise(arr, arg) {
    var matched = false;

    console.log("arr: " + arr);
    if (arr.length > 1) {
        //check the first one
        for (var i=1; i<arr.length; i++) {
            if (arr[0] + arr[i] === arg) {

                sum += (2 *index) + arr.indexOf(arr[i]);
                //console.log("sum: " + sum);

                //strip numbers so they can't be used again second number first but keep index placeholder
                arr.splice(i, 1, "not a number");
                //now remove first number
                arr.splice(0,1);

                //increase the index
                index++;

                //now recursive function again
                pairwise(arr,arg);
                matched = true;
            }
        }

        if (matched == false) {
            ///strip first number if it didn't match any, strip index, and perform recursive
            index++;
            arr.splice(0, 1);
            pairwise(arr, arg);
        }

    }
    else {
        //return the sum of the indices
        console.log(sum);
    }
}

pairwise([1, 4, 2, 3, 0, 5], 7);
```

#### Java
```java
import java.util.*;

public class HelloWorld {

    ArrayList<Integer> matches = new ArrayList<>();
    ArrayList<Integer> temp = new ArrayList<>();

    public static void main(String[] args) {
        ArrayList<Integer> param = new ArrayList<>(Arrays.asList(1, 3, 2, 4));

        int res = new HelloWorld().pairwise(param, 4);
        System.out.println(res);
    }

    private int pairwise(ArrayList<Integer> arr, Integer total) {
        for (Integer item: arr) {
            this.temp.add(item);
        }
        getMatches(this.temp, total);
        return getIndices(this.matches, arr);
    }

    private void getMatches(ArrayList<Integer> arr, Integer total) {
        boolean noMatch = true;

        for (int i=1; i<arr.size(); i++) {
            if (arr.get(0) + arr.get(i) == total) {
                //add to matches
                this.matches.add(arr.get(0));
                this.matches.add(arr.get(i));

                //remove from temp
                this.temp.remove(arr.get(i));
                this.temp.remove(0);

                noMatch = false;
                if (this.temp.size() > 1) {
                    getMatches(this.temp, total);
                }
            }
        }
        if (noMatch) {
            this.temp.remove(0); //remove first one
            if (this.temp.size() > 1) {
                getMatches(this.temp, total);
            }
        }
    }

    private int getIndices(ArrayList<Integer> matches, ArrayList<Integer> array) {
        int count = 0;
        for (Integer item: matches) {
            int index = array.indexOf(item);
            count += index;
            array.set(index, -3000);
        }
        return count;
    }
}
```

#### Python
```python
class Algorithm:
    def __init__(self):
        self.matches = []
        self.temp = []

    def pairwise(self, arr, total):
        for item in arr:
            self.temp.append(item)

        self.get_matches(self.temp, total)
        return self.get_indices(self.matches, arr)

    def get_matches(self, arr, total):
        no_match = True

        if len(self.temp) > 1:
            for i in range(1, len(arr)):
                if arr[0] + arr[i] == total:
                    # add to matches
                    self.matches.append(arr[0])
                    self.matches.append(arr[i])

                    # remove from temp
                    self.temp.remove(arr[i])
                    del self.temp[0]

                    no_match = False
                    self.get_matches(self.temp, total)
                    # don't continue the other iterations of this loop
                    break

            if no_match:
                # remove first one
                del self.temp[0]
                self.get_matches(self.temp, total)

    def get_indices(self, matches, arr):
        count = 0
        for item in matches:
            index = arr.index(item)
            count += index
            arr[index] = -3000
        return count

result = Algorithm().pairwise([0, 0, 0, 0, 1, 1], 1)
print(result)
```