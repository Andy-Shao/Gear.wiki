# DistributionLock
The <b>com.github.andyshao.lock.DistributionLock</b> interface is the core interface in the lock structure. 
The method list:
* unlock()
* lock()
* lockInterruptibly()
* tryLock()
## unlock()
The lock will be change into unlocked after this method is invoked. If the current thread doesn't have the lock, the method will return immediately.
The full method definition is:
```java
void unlock();
```
## lock()
The invoked thread asking for a lock. If there another thread take the lock then the invoked thread will be waiting until it take the lock. When the thread is waiting, the invoked thread is blocking.
The full method definition is:
```java
void lock();
void lock(ExpireMod mode, int times);
```
## lockInterruptibly()
Same function with lock() method. Only one different is that, the invoked thread could throw a InterruptedException when the invoked thread was interrupted.
The full method definition is:
```java
void lockInterruptibly() throws InterruptedException;
void lockInterruptibily() throws InterruptedException;
```
## tryLock()
The invoked thread try to take a lock. If the thread can take a lock, it return true. If the thread can not take a lock, it return false. Noting will be blocking in this situation.
The full method definition is:
```java
boolean tryLock();
boolean tryLock(ExpireMode mode, int time);
```