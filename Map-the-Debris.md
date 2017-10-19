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
import java.util.*;

public class HelloWorld {

    public static void main(String[] args) {

        //create collection of List of Hashmaps
        List<Map<String, String>> param = new ArrayList<>();

        //add to param
        Map<String, String> a = new HashMap<>();
        a.put("name", "iss");
        a.put("avgAlt", "413.6");
        param.add(a);

        Map<String, String> b = new HashMap<>();
        b.put("name", "hubble");
        b.put("avgAlt", "556.7");
        param.add(b);

        Map<String, String> c = new HashMap<>();
        c.put("name", "moon");
        c.put("avgAlt", "378632.55");
        param.add(c);


        String res = Arrays.deepToString(orbitalPeriod(param).toArray());
        System.out.println(res);
    }

    public static List<Map<String, String>> orbitalPeriod(List<Map<String, String>> data){
        double GM = 398600.4418;
        double earthRadius = 6367.4447;
        List<Map<String, String>> res = new ArrayList<>();

        for (Map<String, String> sat: data) {
            double r = earthRadius + Double.parseDouble(sat.get("avgAlt"));
            double orbitalP = Math.round(2*Math.PI*(Math.sqrt((Math.pow(r, 3))/GM)));

            //add to res
            Map<String, String> x = new HashMap<>();
            x.put("name", sat.get("name"));
            x.put("orbitalPeriod", Double.toString(orbitalP));
            res.add(x);
        }
        return res;
    }
}
```

#### Python
```python
import math


def orbital_period(data):
    gm = 398600.4418
    earth_radius = 6367.4447
    result = []

    for sat in data:
        r = earth_radius + sat.get("avgAlt")
        orbital_p = int(round(2*math.pi*(math.sqrt((math.pow(r, 3))/gm))))
        result.append({"name": sat.get("name"), "orbitalPeriod": orbital_p})
    return result

res = orbital_period([{"name": "iss", "avgAlt": 413.6}, {"name": "hubble", "avgAlt": 556.7}, {"name": "moon", "avgAlt": 378632.553}])
print(res)
```