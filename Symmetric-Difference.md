Create a function that takes two or more arrays and returns an array of the `symmetric difference` (`△` or `⊕`) of the provided arrays.

Given two sets (for example set `A = {1, 2, 3}` and set `B = {2, 3, 4}`), the mathematical term "symmetric difference" of two sets is the set of elements which are in either of the two sets, but not in both (`A △ B = C = {1, 4}`). For every additional symmetric difference you take (say on a set `D = {2, 3}`), you should get the set with elements which are in either of the two the sets but not both (`C △ D = {1, 4} △ {2, 3} = {1, 2, 3, 4}`).

#### Javascript
```javascript
function sym(placeholder) {
    //turn args into array
    var args =Array.prototype.slice.call(arguments);

    //find symmetric difference in between two arrays
    var sDiff = function(arr1, arr2) {
        var arrDiff = [];
        for (var i=0; i<arr1.length; i++) {
            if (arr2.indexOf(arr1[i]) == -1 ) {
                arrDiff.push(arr1[i]);
            }
        }
        for (var j=0; j<arr2.length; j++) {
            if (arr1.indexOf(arr2[j]) == -1 ) {
                arrDiff.push(arr2[j]);
            }
        }
        arrDiff.sort(function(a,b) {
            return a-b;
        });
        return arrDiff;
    };

    //reduce array using symmetric
    var answer = args.reduce(sDiff);

    //filter duplicate results
    answer = answer.filter(function(item, pos, self){
        return self.indexOf(item) == pos;
    });


    return answer;
}
```

#### Java
```java
```

#### Python
```python
```