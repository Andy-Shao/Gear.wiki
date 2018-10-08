# Validation in Java
## Demo
```java
@Document
@Constraint(validatedBy = {NotBlankCanNullValidator.class})
@Retention(RUNTIME)
@ReportAsSigleViolation
@Size(min = 1)
public @interface NotBlankCanNull {
  String message() default "{org.example.validation.annotation.notBlankCanNull.message}";
  
  class<?>[] groups() default {};

  class<? extends Payload>[] payload() default {};

  @Target({METHOD, FIELD, ANNOTATION_TYPE, CONSTRUCTOR, PARAMETER})
  @Retention(RUNTIME)
  @Documented
  public @interface List {
    NotBlankCanNull[] value();
  }
}
```