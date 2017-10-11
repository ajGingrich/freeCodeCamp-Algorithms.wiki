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
def truth_check(data, pre):
    for user in data:
        if pre not in user:
            return False
        if not user[pre]:
            return False
    return True


result = truth_check([{"user": "Tinky-Winky", "sex": "male"}, {"user": "Dipsy", "sex": "male"}, 
                      {"user": "Laa-Laa", "sex": "female"}, {"user": "Po", "sex": "female"}], "sex")
print(result)
```