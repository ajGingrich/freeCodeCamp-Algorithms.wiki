Check if a string (first argument, `str`) ends with the given target string (second argument, `target`).

This challenge can be solved with the `.endsWith()` method, which was introduced in ES2015. But for the purpose of this challenge, we would like you to use one of the JavaScript substring methods instead.

#### Javascript
```javascript
function confirmEnding(str, target) {
    if (str.slice(str.length-target.length, str.length) === target) {
        return true;
    }
    else {
        return false;
    }
}
```

#### Java
```java
sdfasdf
```

#### Python
```python
def confirm_ending(arr, end):
    if arr[-len(end):] == end:
        return True
    else:
        return False

result = confirm_ending("He has to give me a new name", "name")
print(result)
```