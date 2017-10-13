Return the number of total permutations of the provided string that don't have repeated consecutive letters. Assume that all characters in the provided string are each unique.

For example, `aa`b should return 2 because it has 6 total permutations (`aab`, `aab`, `aba`, `aba`, `baa`, `baa`), but only 2 of them (`aba` and `aba`) don't have the same letter (in this case `a`) repeating.

#### Javascript
```javascript

function permAlone(str) {
    //make str into array
    var arr = str.split('');
    var allArrays = [];
    //Heap's Algorithm to make new array with all permutations

    var dups = /([a-z])\1/;

    var swap = function (array, pos1, pos2) {
        var temp = array[pos1];
        array[pos1] = array[pos2];
        array[pos2] = temp;

    };

    var permute = function(array, n) {
        n = n || array.length;
        if (n === 1 ) {
            //console.log(array);
            allArrays.push(array.slice(0));
        }
        else {
            for (var i=1; i <= n; i += 1) {
                permute(array, n-1);
                if (n%2) {
                    var j=1;
                }
                else {
                    j=i;
                }
                swap(array, j-1, n-1);
            }
        }

    };
    permute(arr);

    //make each small array into a string
    for (var i=0; i < allArrays.length; i++) {
        allArrays[i] = allArrays[i].join("");
    }

    //filter out Dups
    allArrays = allArrays.filter(function(value) {
        return !dups.test(value);
    });
    //console.log(allArrays);
    return allArrays.length;
}
```

#### Java
```java
```

#### Python
```python
```