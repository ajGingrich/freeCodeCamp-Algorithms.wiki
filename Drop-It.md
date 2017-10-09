Drop the elements of an array (first argument), starting from the front, until the predicate (second argument) returns `true`.

The second argument, `func`, is a function you'll use to test the first elements of the array to decide if you should drop it or not.

Return the rest of the array, otherwise return an empty array.

#### Javascript
```javascript
function dropElements(arr, func) {
    var i = 0;
    while (i < 20) {
        if (func(arr[i])) {
            break;
        }
        arr.shift();

    }

    return arr;
}
dropElements([1, 2, 3], function(n) {return n > 0;});
```

#### Java
```java
```

#### Python
```python
```