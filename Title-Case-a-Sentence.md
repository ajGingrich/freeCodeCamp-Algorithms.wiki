Return the provided string with the first letter of each word capitalized. Make sure the rest of the word is in lower case.

For the purpose of this exercise, you should also capitalize connecting words like "the" and "of".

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