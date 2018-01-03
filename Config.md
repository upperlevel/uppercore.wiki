Bukkit Config Api is fine as it is, but it's main problem is that it works only with Yaml files. That's why we made this little (but big) interface that works directly with the `java.util.Map` or better, thanks to Java 8 method reference, with any interface with the function `Object get(String)`. It just casts Object values to the type needed.

## How to use the Config Api
```java
Map<String, Object> personData = loadDataFromSomewhere("person.something");
Config config = Config.wrap(personData); // or personData::get

// We extract the values from the data...
String name = config.getString("name");
int age = config.getInt("age");
double money = config.getMoney("money");
```

## Config getter types
Foreach gettable type, there are three types of getters in the Config interface:

| Getter type | Description |
| --- | --- |
| getType(String key) | Gets the element of type "T" at the key, if not found returns null or default value if primitive. |
| getType(String key, Object def) | Gets the element of type "T" at the key, if not found returns the default value passed. |
| getTypeRequired(String key) | Gets the element of type "T" at the key, if not found throws a `RequiredPropertyNotFoundException`. |