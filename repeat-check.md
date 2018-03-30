# RepeatCheck
The core interface which can use to repeat check in distribution system. the method list is:
* isRepeat()

## isRepeat() method
The isRepeat() method return a boolean value. If there are others system register this uniqueKey then return true.
Other situation is going to return false.
full method definition is:
```java
boolean isRepeat(String uniqueKey, ExpireMode mode, int times);
boolean isRepeat(String uniqueKey);
```
