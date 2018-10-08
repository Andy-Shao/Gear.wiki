# Spring MVC Demo
For exception processor is a huge problem in Spring MVC. No one want to the original exception processor. The key reason is that the customer want to the self-definition response body in the HTTP message. But the Spring only supply the default error processor which cannot modify it.

# Spring MVC Default JSON Error Filter
```java
@Aspect
@Component
public class BasicErrorControllerAop {
  @Pointcut("execution(* org.springframework.boot.autoconfigure.web.BasicErrorController.*(..))")
  public void processClass(){}

  @Pointcut("execution(public org.springframework.http.ResponseEntity error(javax.servlet.http.HttpServletRequest)")
  public void processMethod(){}

  @Around("processClass() && processMethod()")
  public ResponseEntity<Result<?>> doBasicProfiling(ProceedingJoinPoint pjp) throws Throwable {
    try {
      ResponseEntity<Map<String, Object>> ret = (ResponseEntity<Map<String, Object>>)pjp.proceed(pjp.getArgs());
      var statusCode = ret.getStatusCode();
      String reasonPhrase = ret.getBody("message") == null ? statusCode.getReasonPhrase() : ret.getBody("message");
      return new ResponseEntity<Result<?>>(Result.error(String.valueOf(statusCode.value()), reasonPhrase), statusCode);
    } catch (Exception ex) {
      throw new ResultException(Result.error("500", "Unknown Error"));
    }
  }
}
```

# Self-definition Exception handle
```java
@ControllerAdvice(annotation = {Controller.class, RestController.class})
public class ExceptionAdvice {
  @ExceptionHandler(ResultException.class)
  @ResponseBody
  ResponseEntity<Result<?>> handleControllerException(ResultException ex) {
    var status = getStatus(ex);
    return new ResponseEntity<>(ex.getResult(), status);
  }

  private HttpStatus getStatus(ResultException ex) {
    return getStatus(ex.getResult().getCode());
  }

  private HttpStatus getStatus(String codeStr) {
    try {
      Integer code = Integer.valueOf(codeStr);
      if(code == 200) return HttpStatus.OK;
      return HttpStatus.valueOf(code);
    } catch (IllegalArgumentException e) {
      return HttpStatus.INTERNAL_SERVER_ERROR;
    }
  }
}
```

# Others
```java
@Aspect
@Component
@Order(Integer.MAX_VALUE)
public class ControllerExceptionHandler {
  @Pointcut("execution(* org.example.controller..*(..)")
  public void controllerMethod() {}

  @Pointcut("execution(public * *(..)")
  public void publicMethod() {}

  @Pointcut("@annotation(org.springframework.web.bind.annotation.RequestMapping) || @annotation(org.springframework.web.bind.annotation.PostMapping) || @annotation(org.springframework.web.bind.annotation.GetMapping)")
  public void requestMappingPoint() {}

  @Around("controllerMethod() && publicMethod() && requestMappingPoint()")
  public Object doBasicProfiles(ProceedingJoinPoint pjp) throws Throwable {
    Method method = ((MethodSignature)pjp.getSignature()).getMethod();
    try {
      final Object[] args = pjp.getArgs();
      for(Object arg : args){
        if(arg == null) continue;
        if(arg instanceof BindingResult) {
          BindingResult br = (BindingResult) arg;
          if(br.hasError()) {
            List<ObjectError> errors = br.getAllError();
            if(errors != null) throw new ResultException(Result.error("400", errors.stream()
              .<String>map(it -> it.getDefaultMessage())
              .collect(Collectors.<String>toList())
              .toString()));
          }
        }
      }
      Object retObj = pjp.process(args);
      if(retObj instanceof Result) {
        Result<?> result = (Result<?>) retObj;
        if(!result.isSuccess()) throw new ResultException(result);
      }
    } catch(ResultException e) {
      throw e;
    } catch(Exception e) {
      throw new ResultException(Result.error("500", "Internet server error"));
    }
  }
}
```