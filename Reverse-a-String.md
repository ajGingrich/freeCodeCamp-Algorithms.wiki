Reverse the provided string.

You may need to turn the string into an array before you can reverse it.

Your result must be a string.

```javascript
function reverseString(str) {
    str = str.split("").reverse().join("");
    return str;
}

```