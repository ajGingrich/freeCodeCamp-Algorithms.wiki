We'll pass you an array of two numbers. Return the sum of those two numbers and all numbers between them.

The lowest number will not always come first.

#### Javascript
```javascript
function sumAll(arr) {
    var min = arr.reduce(function(a,b) {
        return Math.min(a,b)});
    var max = arr.reduce(function(a,b) {
        return Math.max(a,b)});
    var sum = 0;

    for (var i= min; i <= max; i++) {
        sum += i;
    }
    return sum;
}

sumAll([4, 1]);
```

#### Java
```java
```

#### Python
```python
```