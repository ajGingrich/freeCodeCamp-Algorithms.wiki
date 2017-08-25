Return the length of the longest word in the provided sentence.

Your response should be a number.

```javascript
function findLongestWord(str) {
    var a = str.split(" ");
    var longest = 0;
    for (var i=0; i < a.length; i++) {
        if (a[i].length > longest ) {
            longest = a[i].length;
        }
    }
    return longest;
}
```