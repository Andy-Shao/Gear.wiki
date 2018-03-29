# DistributionLock
The <b>com.github.andyshao.lock.DistributionLock</b> interface is the core interface in the lock structure. 
The method list:
* unlock()
* lock()
* lockInterruptibly()
* tryLock()
## unlock()
The full method definition is:
```java
void unlock();
```
## lock()
The full method definition is:
```java
void lock();
void lock(ExpireMod mode, int times);
```
## lockInterruptibly()
The full method definition is:
```java
void lockInterruptibly() throws InterruptedException;
void lockInterruptibily() throws InterruptedException;
```
## tryLock()
The full method definition is:
```java
boolean tryLock();
boolean tryLock(ExpireMode mode, int time);
```