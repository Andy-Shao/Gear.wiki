# Definition a Scheduler Pool
```java
import org.springframework.scheduling.concurrent.ThreadPoolTaskScheduler;

public static final ThreadPoolTaskScheduler buildPool() {
  ThreadPoolTaskScheduler scheduler = new ThreadPoolTaskScheduler();
  scheduler.setThreadNamePrefix("YourSchedulerName-ThreadPoolTaskScheduler-");
  scheduler.setDaemon(true);
  scheduler.setPoolSize(1);
  scheduler.initialize();
  return scheduler;
}
```

# do A scheduler
```java
public void schedulerTask(ThreadPoolTaskScheduler scheduler) {
  scheduler.schedule(() -> {
    //do something...
    schedulerTask(scheduler);
  }, 
  LocalDateTimeOperation.toDate().convert(LocalDateTime.now().plus(Duration.ofMinutes(1L))));
}
```