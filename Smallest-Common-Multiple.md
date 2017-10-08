Find the smallest common multiple of the provided parameters that can be evenly divided by both, as well as by all sequential numbers in the range between these parameters.

The range will be an array of two numbers that will not necessarily be in numerical order.

e.g. for 1 and 3 - find the smallest common multiple of both 1 and 3 that is evenly divisible by all numbers between 1 and 3.

#### Javascript
```javascript
function smallestCommons(arr) {
  //get largest
  var largest;
  var smallest;
  
  if (arr[1] > arr[0]) {
    largest = arr[1];
    smallest = arr[0];
  } else {
    largest = arr[0];
    smallest = arr[1];
  }
  
  var found = false;
  var scm = largest * (largest - 1);
  
  while (!found) {
    for (var i=smallest;i <= largest; i++) {
      if (scm % i != 0) {
        scm += largest;
        break;
      }
      if (i == largest && scm % i == 0) {
        found = true;
      }
    }
  }
  return scm;
}
smallestCommons([1,5]);
```

#### Java
```java
public class HelloWorld {
    public static void main(String[] args) {

        int[] param = {1, 13};
        Integer result = smallestCommons(param);
        System.out.println(result);
    }

    private static Integer smallestCommons(int[] arr) {
        int largest;
        int smallest;

        //get largest and smallest
        if (arr[1] > arr[0]) {
            largest = arr[1];
            smallest = arr[0];
        } else {
            largest = arr[0];
            smallest = arr[1];
        }
        
        int scm = largest * (largest-1);
        boolean found = false;

        while (!found) {
            for (int i=smallest; i<=largest; i++) {
                if (scm % i != 0) {
                    scm += largest;
                    break;
                }
                if (i == largest && scm % i == 0) {
                    found = true;
                }
            }
        }
        return scm;
    }
}
```

#### Python
```python
def smallest_commons(arr):
    # get largest
    if arr[1] > arr[0]:
        largest = arr[1]
        smallest = arr[0]
    else:
        largest = arr[0]
        smallest = arr[1]

    scm = largest * (largest - 1)
    found = False

    while not found:
        for i in range(smallest, largest+1):
            if scm % i != 0:
                scm += largest
                break
            if i == largest and scm % i == 0:
                found = True

    return scm

result = smallest_commons([5, 1])
print(result)
```