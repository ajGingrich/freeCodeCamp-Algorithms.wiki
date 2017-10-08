Create a function that looks through an array (first argument) and returns the first element in the array that passes a truth test (second argument).

#### Javascript
```javascript
function findElement(arr, func) {
    var x = arr.filter(func);
    var num = x[0];
    return num;
}

findElement([1, 2, 3, 4], function(num){ return num % 2 === 0; });
```

#### Java
```java
```

#### Python
```python
```