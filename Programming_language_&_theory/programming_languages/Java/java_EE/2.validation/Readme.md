# Validations

Validating data is a common task that occurs throughout an application, from the presentation layer to the persistence layer. Often the same validation logic is implemented in each layer, proving to be time consuming and error-prone. To avoid duplication of these validations in each layer, developers often bundle validation logic directly into the domain model, cluttering domain classes with validation code that is, in fact, metadata about the class itself.

The Java API for JavaBean Validation _Bean Validation_ provides a facility for validating objects, object members, methods, and constructors. In Java EE environments, Bean Validation integrates with Java EE containers and services to allow developers to easily define and enforce validation constraints.

Jakarta Validation is a Java specification which

- lets you express constraints on object models via annotations
- lets you write custom constraints in an extensible way
- provides the APIs to validate objects and object graphs
- provides the APIs to validate parameters and return values of methods and constructors
- reports the set of violations (localized)
- runs on Java SE and is integrated in Jakarta EE

While you can run validation manually, it is more natural to let other specifications and frameworks validate data at the right time (user input in presentation frameworks, business service execution by CDI, entity insert or update by JPA).
Validations is implemented by `Hibernate Validator`.

**Bean Validation Constraints**:- The Bean Validation model is supported by constraints in the form of annotations placed on a field, method, or class of a JavaBeans component, such as a managed bean.

Constraints are defined by the combination of a constraint annotation and a list of constraint validation implementations. The constraint annotation is applied on types, fields, methods, constructors, parameters, container elements or other constraint annotations in case of composition.
Unless stated otherwise the default package name for the Jakarta Validation APIs is jakarta.validation.

Constraints can be built in or user defined. User-defined constraints are called custom constraints.Built-in annotations are annotated with an empty @Constraint annotation to avoid any dependency between the specification API and a specific implementation. Each Jakarta Validation provider must recognize built-in constraint annotations as valid constraint definitions and provide compliant constraint implementations for each. The built-in constraint validation implementation is having a lower priority than an XML mapping definition.

_Constraint annotation_ - A constraint on a JavaBean is expressed through one or more annotations. An annotation is considered a constraint definition if its retention policy contains RUNTIME and if the annotation itself is annotated with jakarta.validation.Constraint.

A constraint is said to be generic if it has at least one constraint validator targeting the element annotated i.e. targeting the (returned) element annotated by the constraint (a bean, a field, a getter, a method/constructor return value or a method/constructor parameter). A constraint is said to be cross-parameter if it has one constraint validator targeting the array of parameters of a method or constructor (to validate the consistency of several method/constructor parameters). A Jakarta Validation constraint is most of the time either a generic constraint or a cross-parameter constraint. In rare situations, a constraint can be both.

Generic constraint annotations can target any of the following ElementTypes:

1. FIELD for constrained attributes
2. METHOD for constrained getters and constrained method return values
3. CONSTRUCTOR for constrained constructor return values
4. PARAMETER for constrained method and constructor parameters
5. TYPE for constrained beans
6. ANNOTATION_TYPE for constraints composing other constraints
7. TYPE_USE for container element constraints

Cross-parameter constraint annotations can target any of the following ElementTypes:

1. METHOD
2. CONSTRUCTOR
3. ANNOTATION_TYPE for cross-parameter constraints composing other cross-parameter constraints

A constraint annotation that is both can target the union of the generic and cross-parameter constraint annotations targets.While other ElementTypes are not forbidden, the provider does not have to recognize and process constraints placed on such types.

_Constraint definition properties_ - A constraint definition may have attributes that are specified at the time the constraint is applied to a JavaBean. The properties are mapped as annotation elements. The annotation element names message, groups, validationAppliesTo and payload are considered reserved names; annotation elements starting with valid are not allowed ; a constraint may use any other element name for its attributes.

`message` - Every constraint annotation must define a message element of type String.

```java
String message() default "{com.acme.constraint.MyConstraint.message}";
```

The message element value is used to create the error message.It is recommended to default message values to resource bundle keys to enable internationalization. It is also recommended to use the following convention: the resource bundle key should be the fully qualified class name of the constraint annotation concatenated to .message

`groups` - Every constraint annotation must define a groups element that specifies the processing groups with which the constraint declaration is associated. The type of the groups parameter is Class<?>[].

```java
Class<?>[] groups() default {};
```

The default value must be an empty array.If no group is specified when declaring the constraint on an element, the Default group is considered declared.Groups are typically used to control the order in which constraints are evaluated, or to perform validation of the partial state of a JavaBean.

`payload` - Constraint annotations must define a payload element that specifies the payload with which the constraint declaration is associated. The type of the payload parameter is Payload[].

```java
Class<? extends Payload>[] payload() default {};
```

The default value must be an empty array.Each attachable payload extends Payload.ayloads are typically used by validation clients to associate some metadata information with a given constraint declaration. Describing payloads as interface extensions as opposed to a string-based approach allows an easier and more type-safe approach. Payloads are typically non-portable. An exception are the Unwrapping.Skip and Unwrapping.

```java
public class Severity {
    public static class Info implements Payload {};
    public static class Error implements Payload {};
}

public class Address {
    @NotNull(message="would be nice if we had one", payload=Severity.Info.class)
    public String getZipCode() { [...] }

    @NotNull(message="the city is mandatory", payload=Severity.Error.class)
    String getCity() { [...] }
}
```

`validationAppliesTo` - validationAppliesTo is used at constraint declaration time to clarify what the constraint targets (i.e. the annotated element, the method return value or the method parameters).
The element validationAppliesTo must only be present for constraints that are both generic and cross-parameter, it is mandatory in this situation. A ConstraintDefinitionException is raised if these rules are violated.

The type of the validationAppliesTo parameter is ConstraintTarget. The default value must be ConstraintTarget.IMPLICIT.

**Built-In Bean Validation Constraints**:- Several built-in constraints are available in the javax.validation.constraints package.Built-in annotations are annotated with an empty @Constraint annotation to avoid any dependency between the specification API and a specific implementation. Each Jakarta Validation provider must recognize built-in constraint annotations as valid constraint definitions and provide compliant constraint implementations for each. The built-in constraint validation implementation is having a lower priority than an XML mapping definition.

- `@Null constraint`:- The value of the field or property must be null.
- `@NotNull constraint`:- The value of the field or property must not be null.
- `@AssertTrue constraint`:- The value of the field or property must be true.
- `@AssertFalse constraint`:- The value of the field or property must be false.
- `@Min constraint` - The annotated element must be a number whose value must be higher or equal to the specified minimum.
- `@Max constraint`:- The value of the field or property must be an integer value lower than or equal to the number in the value element.
- `@DecimalMin`:- The value of the field or property must be a decimal value greater than or equal to the number in the value element.
- `@DecimalMax`:- The value of the field or property must be a decimal value lower than or equal to the number in value element.
- `@Negative constraint` - The annotated element must be a strictly negative number (i.e. 0 is considered as an invalid value).
- `@NegativeOrZero constraint` - The annotated element must be a negative number or 0.
- `@Positive constraint` - The annotated element must be a strictly positive number (i.e. 0 is considered as an invalid value).
- `@PositiveOrZero constraint` - The annotated element must be a positive number or 0.
- `@Size`:- The size of the field or property is evaluated and must match the specified boundaries. If the field or property is a String, the size of the string is evaluated. If the field or property is a Collection,the size of the Collection is evaluated. If the field or property is a Map, the size of the Map is evaluated. If the field or property is an array, the size of the array is evaluated. Use one of the optional max or min elements to specify the boundaries.
- `@Digits`:- The value of field or property must be a number within a specified range.The integer element specifies the maximum integral digits for the number, and fraction element specifies maximum fraction of digits.
- `@Past`:- The value of the field or property must be a date in the past.
- `@PastOrPresent constraint` - The annotated element must be an instant, date or time in the past or in the present.
- `@Future`:- The value of the field or property must be an instant, date or time in the future.
- `@FutureOrPresent constraint` - The annotated element must be an instant, date or time in the present or in the future.
- `@Pattern`:- The value of the field or property must match the regular expression defined in the regexp element.
- `@NotEmpty constraint` - The annotated element must not be null nor empty.
- `@NotBlank`:- The annotated element must not be null and must contain at least one non-whitespace character. Accepts CharSequence.
- `@Email constraint` - The string has to be a well-formed email address. Exact semantics of what makes up a valid email address are left to Jakarta Validation providers. Accepts CharSequence.

```java
// 1. Null & NotNull
@Null(message = "Internal audit code must be null on creation")
private String internalAuditCode;

@NotNull(message = "User ID cannot be null")
private Long userId;

// 2. Strings: NotEmpty, NotBlank, Size, Pattern, Email
@NotBlank(message = "Username cannot be blank or just whitespace")
@Size(min = 3, max = 20, message = "Username must be between 3 and 20 characters")
@Pattern(regexp = "^[a-zA-Z0-9_]+$", message = "Username can only contain letters, numbers, and underscores")
private String username;

@NotEmpty(message = "Email is required")
@Email(message = "Must be a valid email address")
private String email;

// 3. Booleans: AssertTrue, AssertFalse
@AssertTrue(message = "You must accept the terms and conditions")
private boolean termsAccepted;

@AssertFalse(message = "Banned users cannot register")
private boolean isBanned;

// 4. Whole Numbers: Min, Max, Positive, PositiveOrZero, Negative, NegativeOrZero
@Min(value = 18, message = "Attendee must be at least 18 years old")
@Max(value = 120, message = "Please enter a valid age")
private int age;

@Positive(message = "Ticket quantity must be at least 1")
private int ticketQuantity;

@PositiveOrZero(message = "Loyalty points cannot be negative")
private int loyaltyPointsUsed;

@Negative(message = "Temperature offset must be below zero")
private int temperatureOffset;

@NegativeOrZero(message = "Balance adjustment must be zero or negative")
private int balanceAdjustment;

// 5. Decimals: DecimalMin, DecimalMax, Digits
@DecimalMin(value = "0.00", inclusive = true, message = "Ticket price cannot be negative")
@DecimalMax(value = "9999.99", message = "Ticket price cannot exceed 9999.99")
@Digits(integer = 4, fraction = 2, message = "Price must have up to 4 integer digits and 2 decimal places")
private BigDecimal ticketPrice;

// 6. Dates & Times: Past, PastOrPresent, Future, FutureOrPresent
@Past(message = "Date of birth must be in the past")
private LocalDate dateOfBirth;

@PastOrPresent(message = "Registration timestamp cannot be in the future")
private Instant registeredAt;

@Future(message = "Event date must be in the future")
private LocalDate eventDate;

@FutureOrPresent(message = "Check-in date must be today or in the future")
private LocalDate checkInDate;

// 7. Collections / Arrays
@NotEmpty(message = "At least one session must be selected")
@Size(min = 1, max = 5, message = "You can select between 1 and 5 sessions")
private List<String> selectedSessions;
```
