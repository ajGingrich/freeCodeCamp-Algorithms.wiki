Return an English translated sentence of the passed binary string.

The binary string will be space separated.

#### Javascript
```javascript
function binaryAgent(str) {
    var arr = str.split(" ");
    var letters = [];
    for (var i=0; i <arr.length; i++) {
        letters.push(String.fromCharCode(parseInt(arr[i], 2)));
    }
    console.log(letters);
    str = letters.join("");
    return str;
}
```

#### Java
```java
```

#### Python
```python
```