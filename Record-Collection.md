You are given a JSON object representing a part of your musical album collection. Each album has several properties and a unique id number as its key. Not all albums have complete information.

Write a function which takes an album's `id` (like `2548`), a property `prop` (like `"artist"` or `"tracks"`), and a `value` (like `"Addicted to Love"`) to modify the data in this collection.

If `prop` isn't `"tracks"` and `value` isn't empty (`""`), update or set the `value` for that record album's property.

Your function must always return the entire collection object.

There are several rules for handling incomplete data:

If `prop` is `"tracks"` but the album doesn't have a `"tracks"` property, create an empty array before adding the new value to the album's corresponding property.

If prop is `"tracks"` and `value` isn't empty (`""`), push the `value` onto the end of the album's existing `tracks` array.

If `value` is empty (`""`), delete the given `prop` property from the album.

**Hints**
Use `bracket notatio`n when [accessing object properties with variables](https://www.freecodecamp.org/challenges/accessing-objects-properties-with-variables).

Push is an array method you can read about on [Mozilla Developer Network](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/push?v=a).

You may refer back to [Manipulating Complex Objects](https://www.freecodecamp.org/challenges/manipulating-complex-objects) Introducing JavaScript Object Notation (JSON) for a refresher.

#### Javascript
```javascript
// Setup
var collection = {
    "2548": {
        "album": "Slippery When Wet",
        "artist": "Bon Jovi",
        "tracks": [
            "Let It Rock",
            "You Give Love a Bad Name"
        ]
    },
    "2468": {
        "album": "1999",
        "artist": "Prince",
        "tracks": [
            "1999",
            "Little Red Corvette"
        ]
    },
    "1245": {
        "artist": "Robert Palmer",
        "tracks": [ ]
    },
    "5439": {
        "album": "ABBA Gold"
    }
};
// Keep a copy of the collection for tests
var collectionCopy = JSON.parse(JSON.stringify(collection));

// Only change code below this line
function updateRecords(id, prop, value) {
    if (prop != "tracks" && value !== "") {
        collection[id][prop] = value;
    }
    else if (prop == "tracks" && collection[id][prop] === undefined) {
        collection[id][prop] = [];
        collection[id][prop].push(value);
    }
    else if (prop == "tracks" && value !== "") {
        collection[id][prop].push(value);
    }
    else if (value === "") {
        delete collection[id][prop];
    }
    return collection;
}
updateRecords(5439, "tracks", "Take a Chance on Me");
```

#### Java
```java
import javax.json.*;

public class HelloWorld {

    public static void main(String[] args) {

        //create JSON object
        JsonObject collection = Json.createObjectBuilder()
                .add("2548", Json.createObjectBuilder()
                    .add("album", "Slippery When Wet")
                    .add("artist", "Bon Jovi")
                    .add("tracks", Json.createArrayBuilder()
                        .add("Let It Rock")
                        .add("You Give Love a Bad Name")))
                .add("2468", Json.createObjectBuilder()
                    .add("album", "1999")
                    .add("artist", "Prince")
                    .add("tracks", Json.createArrayBuilder()
                        .add("1999")
                        .add("Little Red Corvette")))
                .add("1245", Json.createObjectBuilder()
                    .add("artist", "Robert Palmer")
                    .add("tracks", "stuff")
                    .add("tracks", Json.createArrayBuilder()))
                .add("5439", Json.createObjectBuilder()
                    .add("album", "ABBA Gold"))
                .build();
        
        String res = updateCollection(2468, "artist", "", collection).toString();
        System.out.println(res);
    }

    private static JsonObject updateCollection(int id, String prop, String value, JsonObject data) {
        // javax objects are immutable so can't be edited in Java
        return data;
    }
}
```

#### Python
```python
collection = {
    "2548": {
        "album": "Slippery When Wet",
        "artist": "Bon Jovi",
        "tracks": [
            "Let It Rock",
            "You Give Love a Bad Name"
        ]
    },
    "2468": {
        "album": "1999",
        "artist": "Prince",
        "tracks": [
            "1999",
            "Little Red Corvette"
        ]
    },
    "1245": {
        "artist": "Robert Palmer",
        "tracks": []
    },
    "5439": {
        "album": "ABBA Gold"
    }
}


def update_collection(num, prop, value):
    identify = str(num)

    if value == "":
        del collection[identify][prop]
    else:
        try:
            if value != "tracks":
                collection[identify][prop] = value
            else:
                collection[identify][prop].append(value)
        except KeyError:
            collection[identify][prop] = []
            collection[identify][prop].append(value)

    return collection

result = update_collection(2468, "tracks", "Free")
print(result)
```

