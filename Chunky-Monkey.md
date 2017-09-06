Write a function that splits an array (first argument) into groups the length of `size` (second argument) and returns them as a two-dimensional array.

#### Javascript
```javascript
function chunkArrayInGroups(arr, size) {
    var a = [];
    var x = [];
    for (var i=0; i < (arr.length/size); i++) {
        x = arr.slice(size*i, size*(i+1));
        a.push(x);
    }
    return a;
}

chunkArrayInGroups(["a", "b", "c", "d"], 2);

```

#### Java

#### Python
```python
def chunky_monkey(arr, size):
    res = []
    for i in range(0, int(len(arr)/size)):
        res.append(arr[size*i:size*(i+1)])
    return res

result = chunky_monkey(["a", "b", "c", "d"], 2)
print(result)
```