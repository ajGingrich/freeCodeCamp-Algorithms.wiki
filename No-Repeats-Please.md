Return the number of total permutations of the provided string that don't have repeated consecutive letters. Assume that all characters in the provided string are each unique.

For example, `aa`b should return 2 because it has 6 total permutations (`aab`, `aab`, `aba`, `aba`, `baa`, `baa`), but only 2 of them (`aba` and `aba`) don't have the same letter (in this case `a`) repeating.

#### Javascript
```javascript

function permAlone(str) {
    //make str into array
    var arr = str.split('');
    var allArrays = [];
    //Heap's Algorithm to make new array with all permutations

    var dups = /([a-z])\1/;

    var swap = function (array, pos1, pos2) {
        var temp = array[pos1];
        array[pos1] = array[pos2];
        array[pos2] = temp;

    };

    var permute = function(array, n) {
        n = n || array.length;
        if (n === 1 ) {
            //console.log(array);
            allArrays.push(array.slice(0));
        }
        else {
            for (var i=1; i <= n; i += 1) {
                permute(array, n-1);
                if (n%2) {
                    var j=1;
                }
                else {
                    j=i;
                }
                swap(array, j-1, n-1);
            }
        }

    };
    permute(arr);

    //make each small array into a string
    for (var i=0; i < allArrays.length; i++) {
        allArrays[i] = allArrays[i].join("");
    }

    //filter out Dups
    allArrays = allArrays.filter(function(value) {
        return !dups.test(value);
    });
    //console.log(allArrays);
    return allArrays.length;
}
```

#### Java
```java
public class HelloWorld {
    private int count = 0;

    public static void main(String[] args) {

        int res = new HelloWorld().permAlone("abcdefa");
        System.out.println(res);
    }

    private int permAlone(String string) {

        // make character array
        char[] c = new char[string.length()];
        for (int i=0; i<string.length(); i++) {
            c[i] = string.charAt(i);
        }

        permute(c, c.length);
        return this.count;
    }

    private void permute(char[] arr, int n) {
        //Heaps Algorithm
        if (n == 1) {
            if (hasNoRepeats(arr)) {
                this.count++;
            }
        } else {
            for (int i=0; i<n; i++) {
                permute(arr, n-1);
                if (n % 2 == 1) {
                    swap(arr, 0, n-1);
                } else {
                    swap(arr, i, n-1);
                }
            }
        }
    }

    private static void swap(char[] arr, int a, int b) {
        char temp = arr[b];
        arr[b] = arr[a];
        arr[a] = temp;
    }

    private boolean hasNoRepeats(char[] arr) {
        for (int i=0; i<arr.length-1; i++) {
            if (arr[i] == arr[i+1]) {
                return false;
            }
        }

        return true;
    }
}
```

#### Python
```python
class Algorithm:
    def __init__(self):
        self.count = 0

    def perm_alone(self, string):

        arr = list(string)
        self.permute(arr, len(arr))
        return self.count

    def permute(self, arr, n):
        if n == 1:
            if self.has_no_repeats(arr):
                self.count += 1
        else:
            for i in range(n):
                self.permute(arr, n-1)
                if n % 2 == 1:
                    self.swap(arr, 0, n-1)
                else:
                    self.swap(arr, i, n-1)

    def swap(self, arr, a, b):
        temp = arr[a]
        arr[a] = arr[b]
        arr[b] = temp

    def has_no_repeats(self, arr):
        for i in range(len(arr)-1):
            if arr[i] == arr[i+1]:
                return False
        return True

result = Algorithm().perm_alone("abfdefa")
print(result)
```