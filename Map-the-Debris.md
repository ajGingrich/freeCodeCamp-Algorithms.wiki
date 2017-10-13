Return a new array that transforms the element's average altitude into their orbital periods.

The array will contain objects in the format `{name: 'name', avgAlt: avgAlt}`.

You can read about orbital periods on [wikipedia](https://en.wikipedia.org/wiki/Orbital_period).

The values should be rounded to the nearest whole number. The body being orbited is Earth.

The radius of the earth is 6367.4447 kilometers, and the GM value of earth is 398600.4418 km3s-2.

#### Javascript
```javascript
function orbitalPeriod(arr) {
    var GM = 398600.4418;
    var earthRadius = 6367.4447;

    var result = [];

    //loop for more than one case
    for (var i =0; i <arr.length; i++) {
        var r = earthRadius + arr[i].avgAlt;
        var orbitalP = Math.round(2*Math.PI*(Math.sqrt((Math.pow(r, 3))/GM)));
        result.push({"name": arr[i].name, "orbitalPeriod": orbitalP});
    }

    return result;
}
```

#### Java
```java
```

#### Python
```python
```