# Why & What
A kind of interfaces which can run some process after system starting!
Do it with Spring is great choice.
For this running after which can analysis a graph sequence running running process. 

# Configure with Spring
```java
@Configuration
public class StartReadyEventListener implements ApplicationListener<ApplicationReadyEvent> {
  @Override
  public void onApplicationEvent(ApplicationReadyEvent event) {
    final ConfigurableApplicationContext applicationContext = event.getApplicationContext();
    DefaultAfterStartedProcess afterStartedProcess = new DefaultAfterStartedProcess();
    afterStartedProcess.process(new AfterStartedContext(){
      @Override
      public List<String> getBeanNameForAnnotation(Class<? extends Annotation> annotation){
        return Arrays.asList(applicationContext.getBeanNameForAnnotation(annotation));
      }

      @Override
      public <E> getBean(String beanName, Class<E> beanClass) {
        return applicationContext.getBean(beanName, beanClass);
      }

      @Override
      public Object getBean(String beanName) {
        return applicationContext.getBean(beanName);
      }
    });
  }
}
```