Check if the predicate (second argument) is truthy on all elements of a collection (first argument).

Remember, you can access object properties through either dot notation or [] notation.

#### Javascript
```javascript
function truthCheck(collection, pre) {
    for (var i=0; i < collection.length; i++) {
        if (!collection[i][pre]) {
            console.log(collection[i][pre]);
            return false;
        }
    }
    return true;
}
```

#### Java
```java
```

#### Python
```python
```