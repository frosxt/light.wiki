PlaceholderBuilder allows you to convert a placeholder (e.g. %name%) to its proper String (e.g. frosxt).
This means that if you parse a string that contains `%name%`, and there is a registered placeholder of that key, then it will be converted to `frosxt`, or whatever the value is.

## Creating an Instance
You need to create a new PlaceholdeBuilder instance, which can be achieved by doing:
* `PlaceholderBuilder placeholderBuilder = new PlaceholderBuilder()`

### Registering placeholders

You can add placeholders using two methods:
* `placeholderBuilder.addPlaceholder(String placeholder, String replacement)`
* `placeholderBuilder.addPlaceholders(Map<String, String> placeholders)`

## Example Usage
``` java
Map<String, String> placeholders = new HashMap<>();
map.put("%name%", "frosxt")

PlaceholderBuilder placeholderBuilder = new PlaceholderBuilder();
placeholderBuilder.addPlaceholders(placeholders);
placeholderBuilder.addPlaceholder("%language%", "Java");

System.out.println(placeholderBuilder.parse("Name: %name%"));
System.out.println(placeholderBuilder.parse("Language: %language%"));
```

The following code would be output:
```
Name: frosxt
Language: Java
```