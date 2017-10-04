Convert a string to spinal case. Spinal case is all-lowercase-words-joined-by-dashes.

#### Javascript
```javascript
function spinalCase(str) {
    str = str.replace(/([a-z])([A-Z])/g, "$1 $2" ).toLowerCase().replace(/\W/g, "-").replace(/_/g, "-");
    return str;
}
spinalCase("thisIsSpinalTap");
```

#### Java
```java
```

#### Python
```python
```