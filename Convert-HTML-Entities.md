Convert the characters `&`, `<`, `>`, `"` (double quote), and `'` (apostrophe), in a string to their corresponding HTML entities.

#### Javascript
```javascript
function convertHTML(str) {
    str = str.replace(/&/g, "&amp;").replace(/</g, "&lt;").replace(/>/g, "&gt;");
    str = str.replace(/"/g, "&quot;").replace(/'/g, "&apos;");
    return str;
}
convertHTML("Hamburgers < Pizza < Tacos");
```

#### Java
```java
public class Algorithm {
    public static void main(String[] args) {

        String result = convertHTML("Shindler's List");
        System.out.println(result);
    }

    private static String convertHTML(String sentence) {
        return sentence.replaceAll("&", "&amp;").replaceAll("<","&lt;").replaceAll(">", "&gt;").replaceAll("\"", "&quot;").replaceAll("'", "&apos;");
    }
}
```

#### Python
```python
```

