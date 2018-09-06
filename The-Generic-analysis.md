# Why ?
The Generic type class is a kind of common java class type. e.g. java.util.List<T>
Java language remove the Generic informations in the system. But for all of *.class files there are signature table which store Generic type infos. So we can use it & try to analysis some of information from it.

# Core Design
All of Generic type will save in a multi-tree, which you can read and take it. 
The core tree node codes is that:
```java
@Data
@SuppressWarnings("serial")
public class GenericNode implements Serializable{
    private final List<GenericNode> componentTypes = new ArrayList<>();
    @Setter(AccessLevel.PACKAGE)
    private Class<?> declareType;
    @Setter(AccessLevel.PACKAGE)
    private boolean isGeneiric = false;
    @ToString.Exclude
    @EqualsAndHashCode.Exclude
    @Setter(AccessLevel.PACKAGE)
    @Getter(AccessLevel.PACKAGE)
    private GenericNode parent;
    @EqualsAndHashCode.Exclude
    private String typeVariable;
}
```
For a basic java.util.ArrayList<String> class which will build a GenericNode Object which look like that:
```json
{
  "componentType":{
    "componentType":null,
    "declareType":java.lang.String,
    "isGeneric":false,
    "parent": your parent
  },
  "declareType":java.util.ArrayList,
  "isGeneric":true,
  "parent":null
}
```

