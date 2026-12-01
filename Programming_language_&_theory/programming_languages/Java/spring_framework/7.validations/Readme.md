# Validations, Data Binding & Type Conversion

The Spring Framework provides support for the Java Bean Validation API.
Spring supports Java Bean Validation through setup infrastructure and an adaptor to Spring’s own Validator contract. Applications can enable Bean Validation once globally.Spring provides a Validator contract is both basic and eminently usable in every layer of an application.

`Data binding` is useful for letting user input be dynamically bound to the domain model of an application (or whatever objects you use to process user input). Spring provides the aptly named DataBinder to do exactly that. The Validator and the DataBinder make up the validation package, which is primarily used in but not limited to the web layer.

Spring’s DataBinder and the lower-level BeanWrapper both use PropertyEditorSupport implementations to parse and format property values. The PropertyEditor and PropertyEditorSupport types are part of the JavaBeans specification and are also explained in this chapter. Spring’s core.convert package provides a general type conversion facility, as well as a higher-level format package for formatting UI field values. You can use these packages as simpler alternatives to PropertyEditorSupport implementations. T

**Web MVC Validation**:- In the web layer, applications can further register controller-local Spring Validator instances per DataBinder which can be useful for plugging in custom validation logic.
Spring MVC has built-in validation for @RequestMapping methods, including Java Bean Validation. Validation may be applied at one of two levels:

1. Java Bean Validation is applied individually to an `@ModelAttribute`, `@RequestBody`, and `@RequestPart` method parameter annotated with `@jakarta.validation.Valid` or Spring’s `@Validated` so long as it is a command object rather than a container such as Map or Collection, it does not have Errors or BindingResult immediately after in the method signature, and does not otherwise require method validation. MethodArgumentNotValidException is the exception raised when validating a method parameter individually.
2. Java Bean Validation is applied to the method when `@Constraint` annotations such as @Min, @NotBlank and others are declared directly on method parameters, or on the method for the return value, and it supersedes any validation that would be applied otherwise to a method parameter individually because method validation covers both method parameter constraints and nested constraints via @Valid. HandlerMethodValidationException is the exception raised validation is applied to the method.

Applications should handle both MethodArgumentNotValidException and HandlerMethodValidationException since either may be raised depending on the controller method signature. The two exceptions, however are designed to be very similar, and can be handled with almost identical code. The main difference is that the former is for a single object while the latter is for a list of method parameters.

By default, if Bean Validation is present on the classpath (for example, Hibernate Validator), the LocalValidatorFactoryBean is registered as a global Validator for use with @Valid and @Validated on controller method arguments.

`@Valid` is the standard Jakarta Validation annotation used to trigger validation (including nested objects),
Use @Valid to validate incoming request data automatically.Triggers validation of an object on the method level.It is used with BindingResult interface to capture validation errors.It automatically bootstraps the default JSR 380 implementation — Hibernate Validator — and validates the argument.

Method validation may be used in combination with Errors or BindingResult method parameters. However, the controller method is called only if all validation errors are on method parameters with an Errors immediately after. If there are validation errors on any other method parameter then HandlerMethodValidationException is raised.

```java
public String addUser(@Valid @RequestBody User user, BindingResult result){
    if(result.hasErrors()){
        return "Validation errors: " + result.getAllErrors();
    }
    return "User added" + user.getName();
}
```

`@Validated` - Variant of JSR-303's jakarta.validation.Valid, supporting the specification of validation groups. Designed for convenient use with Spring's JSR-303 support but not JSR-303 specific.Can be used, for example, with Spring MVC handler methods arguments. Supported through org.springframework.validation.SmartValidator's validation hint concept, with validation group classes acting as hint objects.
@Validated is a Spring-specific annotation that adds support for validation groups and method-level validation.Validation Groups: Apply different rules to the same class depending on the scenario (e.g., id must be @Null when creating, but @NotNull when updating).
Validating Path Variables & Query Params: Place @Validated at the top of your Controller or Service class to validate individual method parameters.

```java
@Validated // Enables validation on @RequestParam and @PathVariable
public class UserController{
    //validating dto
   @PostMapping
   public ResponseEntity<String> createUser(@Valid @RequestBody UserRequest request){}

    //Validating PathVariable
    @GetMapping("/{userId}")
    public ResponseEntity<User> getUserById(@PathVariable
                            @Min(value = 1,message = "{min_user_id_value}")  Integer userId) throws UsernotFoundException {}

    //Validating RequestParam
    @GetMapping
    public ResponseEntity<User> getUserBetween(
        @RequestParam(defaultValue = "2025-10-01") @PastOrPresent(message = "{start_date}") LocalDate startDate,
        @RequestParam(defaultValue = "2025-12-01") @PastOrPresent(message = "{end_date}") LocalDate endDate) throws UsernotFoundException {}
}

//message.properties
min_user_id_value="User Id must be greater than 1"
start_date=
end_date=
```
