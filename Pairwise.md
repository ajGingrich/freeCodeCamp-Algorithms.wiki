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
```

#### Python
```python
```