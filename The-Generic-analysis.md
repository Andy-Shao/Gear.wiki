# Why ?
The Generic type class is a kind of common java class type. e.g. java.util.List&lt;T&gt;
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
For a basic java.util.ArrayList&lt;String&gt; class which will build a GenericNode Object -> node which is the definition:
```java
GenericNode node = new GenericNode();
node.setParent(null);
node.setDeclareType(ArrayList.class);
node.setIsGeneric(true);
List<GenericNode> ls = new ArrayList<>();
node.setComponentType(ls);
GenericNode child = new GenericNode();
ls.add(child);
child.setParent(node);
child.setDeclareType(String.class);
child.setComponentType(new ArrayList<>());
```
# How to use it?
## a Generic class
```java
public class YourClass {
    public Map<String, Object> yourMethod(){
        return null;
    }
}
```
## code demo
```java
Method method = MethodOperation.getDeclareMethod(YourClass.class, "yourMethod");
GenericNode node = MethodOperation.getReturnTypeInfo(method);
```
For codes example Let us see how to use it.

# Others
* MethodOperation#getReturnTypeInfo
* MethodOperation#getParameterTypesInfo
* FieldOperation#getFieldTypeInfo
