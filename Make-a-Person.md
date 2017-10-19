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
public class HelloWorld {
    public static void main(String[] args) {
        Person p = new Person("Bob Ross");
        System.out.println(p.getFirstName());
    }
}
```

**Person.java**
```java
public class Person {
    private String firstName;
    private String lastName;

    Person(String fullName) {
        this.firstName = fullName.split(" ")[0];
        this.lastName = fullName.split(" ")[1];
    }

    public String getFirstName() {
        return this.firstName;
    }

    public String getLasttName() {
        return this.lastName;
    }

    public String getFullName() {
        return this.firstName + " " + this.lastName;
    }

    public void setFirstName(String first) {
        this.firstName = first;
    }

    public void setLastName(String last) {
        this.lastName = last;
    }

    public void setFullName(String firstAndLast) {
        this.firstName = firstAndLast.split(" ")[0];
        this.lastName = firstAndLast.split(" ")[1];
    }
}
```

#### Python
```python
class Person:
    def __init__(self, full_name):
        self.__first_name = full_name.split(' ')[0]
        self.__last_name = full_name.split(' ')[1]

    def get_first_name(self):
        return self.__first_name

    def get_last_name(self):
        return self.__last_name

    def get_full_name(self):
        return self.__first_name + " " + self.__last_name

    def set_first_name(self, name):
        self.__first_name = name

    def set_last_name(self, name):
        self.__last_name = name

    def set_full_name(self, full_name):
        self.__first_name = full_name.split(' ')[0]
        self.__last_name = full_name.split(' ')[1]

p = Person('Bob Ross')
p.set_full_name("Haskell Curry")
print(p.get_full_name())
```