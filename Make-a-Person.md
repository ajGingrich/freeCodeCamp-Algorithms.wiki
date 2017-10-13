Fill in the object constructor with the following methods below:

    getFirstName()
    getLastName()
    getFullName()
    setFirstName(first)
    setLastName(last)
    setFullName(firstAndLast)

Run the tests to see the expected output for each method.

The methods that take an argument must accept only one argument and it has to be a string.

These methods must be the only available means of interacting with the object.

#### Javascript
```javascript
var Person = function(firstAndLast) {
    //Name information from input
    var arr = firstAndLast.split(" ");
    var FirstName = arr[0];
    var LastName = arr[1];

    // Methods //////
    //get names
    this.getFirstName = function() {
        return FirstName;
    };
    this.getLastName = function() {
        return LastName;
    };
    this.getFullName = function() {
        //console.log(this.FirstName + " " + this.LastName);
        return FirstName + " " + LastName;
    };
    // set names //
    this.setFirstName = function(first) {
        FirstName = first;
    };
    this.setLastName = function(last) {
        LastName = last;
    };
    this.setFullName = function(firstAndLast) {
        var arr = firstAndLast.split(" ");
        FirstName = arr[0];
        LastName = arr[1];
    };


};

var bob = new Person('Bob Ross');
bob.getFullName();
console.log(Object.keys(bob).length);
```

#### Java
```java
```

#### Python
```python
```