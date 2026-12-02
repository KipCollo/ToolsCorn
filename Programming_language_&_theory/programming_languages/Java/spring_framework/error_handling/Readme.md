# Error & Exceptions Handling & Fault-Tolerant systems

## Error & Exceptions Handling

Every HTTP request must result in an HTTP response. If an exception is thrown during processing, Spring must translate that Java exception into an HTTP status code and response body.

- Default Behavior: Unhandled custom exceptions automatically return 500 Internal Server Error.
- Built-in Exceptions: Spring automatically maps its own internal exceptions to status codes (e.g., MethodArgumentNotValidException → 400 Bad Request, HttpRequestMethodNotSupportedException → 405 Method Not Allowed).

Spring offers a handful of ways to translate exceptions to responses:

1. Certain Spring exceptions are automatically mapped to specific HTTP status codes.
2. An exception can be annotated with @ResponseStatus to map it to an HTTP status code.
3. A method can be annotated with @ExceptionHandler to handle the exception.

The simplest way to handle an exception is to map it to the HTTP status code to be placed on the response.

**Automatic Mapping exceptions to HTTP status codes**:- Out of the box, Spring automatically maps a dozen of its own exceptions to appropriate status codes.

1. BindException - 400 - Bad Request
2. ConversionNotSupportedException -500 - Internal Server Error
3. HttpMediaTypeNotAcceptableException - 406 - Not Acceptable
4. HttpMediaTypeNotSupportedException - 415 - Unsupported Media Type
5. HttpMessageNotReadableException - 400 - Bad Request
6. HttpMessageNotWritableException - 500 - Internal Server Error
7. HttpRequestMethodNotSupportedException - 405 - Method Not Allowed
8. MethodArgumentNotValidException - 400 - Bad Request
9. MissingServletRequestParameterException - 400 - Bad Request
10. MissingServletRequestPartException - 400 - Bad Request
11. NoSuchRequestHandlingMethodException - 404 - Not Found
12. TypeMismatchException - 400 - Bad Request

The exceptions are usually thrown by Spring itself as the result of something going wrong in DispatcherServlet or while performing validation. For example, if DispatcherServlet can’t find a controller method suitable to handle a request, a NoSuchRequestHandlingMethodException will be thrown, resulting in a response with a status code of 404 (Not Found).

**@ResponseStatus annotation** - Although these built-in mappings are helpful, they do no good for any application exceptions that may be thrown. Fortunately, Spring offers a way to map exceptions to HTTP status codes via the @ResponseStatus annotation.
@ResponseStatus - Marks method or exception class with HTTP status code and reason. It is possible to provide a custom reason message.

```java
@RequestMapping(value="/{spittleId}", method=RequestMethod.GET)
public String spittle( @PathVariable("spittleId") long spittleId,Model model) {
    Spittle spittle = spittleRepository.findOne(spittleId);
    if (spittle == null) { throw new SpittleNotFoundException();}
}
```

Here, a Spittle is retrieved by its ID from the SpittleRepository. If findOne() returns a Spittle object, that Spittle is put into the model, and the view whose name is spittle is tasked with rendering it in the response. But if findOne() returns null, then a SpittleNotFoundException is thrown. For now, SpittleNotFoundException is a simple unchecked exception that looks like this:

```java
public class SpittleNotFoundException extends RuntimeException {
    public SpittleNotFoundException(String message){
        super(message);
    }
}
```

If the spittle() method is called on to handle a request, and the given ID comes up empty, the SpittleNotFoundException will (by default) result in a response with a 500 (Internal Server Error) status code. In fact, in the event of any exception that isn’t otherwise mapped, the response will always have a 500 status code. But you can change that by mapping SpittleNotFoundException otherwise.
When SpittleNotFoundException is thrown, it’s a situation where a requested resource isn’t found. The HTTP status code of 404 is precisely the appropriate response status code when a resource isn’t found. So, let’s use @ResponseStatus to map SpittleNotFoundException to HTTP status code 404.

````java
@ResponseStatus(value=HttpStatus.NOT_FOUND,reason="Spittle Not Found")
public class SpittleNotFoundException extends RuntimeException {
}

```java
@ResponseStatus(httpStatus.NOT_FOUND)
public class ResourceNotFound extends RuntimeException{
    public ResourceNotFoundException(String message){ super(message); }
}
````

After introducing this @ResponseStatus annotation, if a SpittleNotFoundException were to be thrown from a controller method, the response would have a status code of 404 and a reason of Spittle Not Found.
@ResponseStatus - Marks a method or exception class with the status ResponseStatus.code() and ResponseStatus.reason() that should be returned.

**Exception-handling methods**:- Mapping exceptions to status codes is simple and sufficient for many cases. But what if you want the response to carry more than just a status code that represents the error that occurred, Rather than treat the exception generically as some HTTP error, maybe you’d like to handle the exception the same way you might handle the request itself.

If @ExceptionHandler methods can handle exceptions thrown from any handler method in the same controller class, you might be wondering if there’s a way they can handle exceptions thrown from handler methods in any controller. As of Spring 3.2 they certainly can, but only if they’re defined in a controller advice class.

Spring MVC Framework provides following mechanisms to help us achieve exception handling:

1. Controller Based: You can define exception handler methods in a Controller class. To do so, they have to annotate the methods with @ExceptionHandler annotation.
2. Global Exception Handler: Spring provides @ControllerAdvice annotation for exception handling as cross-cutting concern. We can mark any class as global exception handler by using this annotation.
3. HandlerExceptionResolver implementation: Spring Framework provides HandlerExceptionResolver interface that can be implemented to create a global exception handler.

_`@ExceptionHandler` annotation_ – Handles specific exceptions in a controller.We can use @ExceptionHandler to annotate methods that Spring automatically invokes when the given exception occurs. We can specify the exception either with the annotation or by declaring it as a method parameter, which allows us to read out details from the exception object to handle it correctly. The method itself is handled as a Controller method, so:

1. It can return an object that is rendered into the response body, or a complete ResponseEntity. Content Negotiation is allowed here since Spring 6.2.
2. It can return a ProblemDetail object. Spring will set the Content-Type header automatically to “application/problem+json“.
3. We can specify a return code with @ResponseStatus.

@ExceptionHandler - Annotation for handling exceptions in specific handler classes and/or handler methods.Can be configured to handle specific exceptions and custom error responses.

```java
@ResponseStatus(HttpStatus.BAD_REQUEST)
@ExceptionHandler(CustomException1.class)
public void handleException1() { }
```

We could also declare the handled exception as a method parameter, for example, to read out exception details and create an RFC-9457-compliant problem details object:

```java
@ResponseStatus(HttpStatus.BAD_REQUEST)
@ExceptionHandler
public ProblemDetail handleException2(CustomException2 ex) {
    // ...
}
```

Since Spring 6.2, we can write different exception handlers for different content types:

```java
@ResponseStatus(HttpStatus.BAD_REQUEST)
@ExceptionHandler( produces = MediaType.APPLICATION_JSON_VALUE )
public CustomExceptionObject handleException3Json(CustomException3 ex) {
    // ...
}
```

We can place such handler methods in the controller class.

_Global Exception Handler_:- Certain aspects of controller classes might be handier if they could be applied broadly across all controllers in a given application. @ExceptionHandler methods, for instance, could prove useful in handling exceptions across multiple controllers. If a particular exception is thrown from multiple controller classes, you might find yourself duplicating the same @ExceptionHandler method in all of those controllers. Or, to avoid the duplication, you might create a base controller class that all of your controllers could extend to inherit the common @ExceptionHandler method.
Spring 3.2 brings another option to the table: controller advice. A controller advice is any class that’s annotated with @ControllerAdvice and has one or more of the following kinds of methods:

1. @ExceptionHandler-annotated
2. @InitBinder-annotated
3. @ModelAttribute-annotated

Those methods in an `@ControllerAdvice-annotated` class are applied globally across all @RequestMapping-annotated methods on all controllers in an application.The @ControllerAdvice annotation is itself annotated with @Component. Therefore,an @ControllerAdvice-annotated class will be picked up by component-scanning, just like an @Controller-annotated class.

One of the most practical uses for @ControllerAdvice is to gather all @ExceptionHandler methods in a single class so that exceptions from all controllers are handled consistently in one place.
`@ControllerAdvice` – Global exception handling across multiple controllers.It is a specialization of @Component for classes that declare @ExceptionHandler, @InitBinder, or @ModelAttribute methods to be shared across multiple @Controller classes.

```java
@ControllerAdvice
public class GlobalExceptionHandler {
    @ExceptionHandler(DuplicateSpittleException.class)
    public String duplicateSpittleHandler() { return "error/duplicate";}
}
```

Now, if a DuplicateSpittleException is thrown from any controller method, no matter which controller it’s in, this duplicateSpittleHandler() method will be called to handle the exception. The @ExceptionHandler-annotated method can be written much like an @RequestMapping-annotated method.

`@InitBinder` registers custom edotors for data binding, validation,type conversions, and pre-processing during binding.

```java
@ExceptionHandler(SpittleNotFoundException.class)
public ResponseEntity<Error> spittleNotFound(SpittleNotFoundException e) {
    long spittleId = e.getSpittleId();
    Error error = new Error(4, "Spittle [" + spittleId + "] not found");
    return new ResponseEntity<Error>(error, HttpStatus.NOT_FOUND);
}
```

The @ExceptionHandler annotation can be applied to controller methods to handle specific exceptions. Here, it’s indicating that if a SpittleNotFoundException is thrown from any of the handler methods in the same controller, the spittleNotFound() method should be called to handle that exception.

```java
public class SpittleNotFoundException extends RuntimeException {
    private long spittleId;
    public SpittleNotFoundException(long spittleId) {
        this.spittleId = spittleId;
    }
    public long getSpittleId() {
        return spittleId;
    }
}
```

Now you can remove most of the error handling from the spittleById() method:

```java
@RequestMapping(value="/{id}", method=RequestMethod.GET)
public ResponseEntity<Spittle> spittleById(@PathVariable long id) {
    Spittle spittle = spittleRepository.findOne(id);
    if (spittle == null) { throw new SpittleNotFoundException(id); }
    return new ResponseEntity<Spittle>(spittle, HttpStatus.OK);
}
```

Knowing that the error handler method always returns an Error and always responds with an HTTP status code of 404 (Not Found), you can apply a similar cleanup process to spittleNotFound():

```java
@ExceptionHandler(SpittleNotFoundException.class)
@ResponseStatus(HttpStatus.NOT_FOUND)
public @ResponseBody Error spittleNotFound(SpittleNotFoundException e) {
    long spittleId = e.getSpittleId();
    return new Error(4, "Spittle [" + spittleId + "] not found");
}
```

```java
@GetMapping("/{userId}")
public ResponseEntity<User> getUserById(@PathVariable Integer userId) throws UsernotFoundException {
    return ResponseEntity.status(HttpStatus.OK).body(userService.getUserById(userId));
}
```

```java
public class ErrorDTO {
    private String message;
    private HttpStatus status;
    private Integer code;
    private LocalDateTime timestamp;
    //NoArgsConstructor
    //AllArgsConstructor
    //setters and getters
}
```

Instead of writing middleware manually, Spring uses `@RestControllerAdvice` to catch exceptions from any layer (Controller, Service, Repository) and map them to standardized HTTP responses.
@RestControllerAdvice - A convenience annotation that is itself annotated with @ControllerAdvice and @ResponseBody.Used for global RESTful exception handling.

```java
@RestControllerAdvice
public class ExceptionController {

    @ExceptionHandler(UsernameNotFoundException.class)
    public ResponseEntity<ErrorDTO> handleUserNotFoundException(UsernotFoundException exception){
        ErrorDTO errorDTO = new ErrorDTO();
        errorDTO.setMessage(exception.getMessage());
        errorDTO.setCode(HttpStatus.NOT_FOUND.value());
        errorDTO.setStatus(HttpStatus.NOT_FOUND);
        errorDTO.setTimestamp(LocalDateTime.now());

        return ResponseEntity.status(errorDTO.getStatus()).body(errorDTO);
    }
}

```

```sh
{
    "message": "User with ID 103 NOT FOUND",
    "status": "NOT_FOUND",
    "code": 404,
    "timestamp": "2025-12-05T23:58:08.262514567"
}
```

```java
@Getter
@Setter
public class User{
    @JsonProperty("f-name")
    String firstName;
    String lastName;
    @JsonProperty("pass")
    String password;
}
```

---

Because ResponseEntity allows you to specify the response’s status code, it seems like a good choice for communicating an HTTP 404 error when the Spittle can’t be found.

```java
@RequestMapping(value="/{id}", method=RequestMethod.GET)
public ResponseEntity<Spittle> spittleById(@PathVariable long id) {
    Spittle spittle = spittleRepository.findOne(id);
    HttpStatus status = spittle != null ? HttpStatus.OK : HttpStatus.NOT_FOUND;
    return new ResponseEntity<Spittle>(spittle, status);
}
```

A new ResponseEntity is created to carry the Spittle and the status code to the client.
In addition to carrying response headers, a status code, and a payload, ResponseEntity implies the semantics of @ResponseBody, so the payload will be rendered into the response body just as if the method were annotated with @ResponseBody. There’s no need to annotate the method with @ResponseBody if it returns ResponseEntity.

```java
@GetMapping("/{userId}")
public ResponseEntity<?> getUserById(@PathVariable Integer userId){
    try {
        return ResponseEntity.status(HttpStatus.OK).body(userService.getUserById(userId));
    } catch (UsernotFoundException e) {
        return ResponseEntity.status(HttpStatus.NOT_FOUND).body(e.getMessage());
    }
}
```

```bash
User with ID 103 NOT FOUND
```

Now the client is given a proper status code if the Spittle it asks for can’t be found. But the body of the response is still empty in that case. You’d like for the body to carry additional error information.Let’s try again. First, define an Error object to carry the error information:

```java
public class Error {
    private int code;
    private String message;

    public Error(int code, String message) {
        this.code = code;
        this.message = message;
    }
    public int getCode() {
        return code;
    }
    public String getMessage() {
        return message;
    }
}
```

```java
@RequestMapping(value="/{id}", method=RequestMethod.GET)
public ResponseEntity<?> spittleById(@PathVariable long id) {
    Spittle spittle = spittleRepository.findOne(id);
    if (spittle == null) {
        Error error = new Error(4, "Spittle [" + id + "] not found");
        return new ResponseEntity<Error>(error, HttpStatus.NOT_FOUND);
    }
    return new ResponseEntity<Spittle>(spittle, HttpStatus.OK);
}
```

Now this controller method should behave as you wish. If the Spittle is found, it’s returned, wrapped in a ResponseEntity with a status code of 200 (OK). On the other hand, if findOne() returns null, you construct an Error object and return it wrapped in a ResponseEntity with a status code of 404 (Not Found).

First, it’s a bit more involved than when we started. There’s a bit more logic involved, including a conditional statement. And the fact that the method returns ResponseEntity<?> feels wrong. The generic use of ResponseEntity leaves too much open for interpretation or mistake.Fortunately, you can fix this with an error handler.

```java
@GetMapping("/{userId}")
public ResponseEntity<User> getUserById(@PathVariable Integer userId) throws UsernotFoundException {
    return ResponseEntity.status(HttpStatus.OK).body(userService.getUserById(userId));
}
```

```bash
{
    "timestamp": "2025-12-05T20:14:25.078+00:00",
    "status": 500,
    "error": "Internal Server Error",
    "path": "/users/103"
}
```

- `ResponseEntityExceptionHandler` – Provides default exception handling.

_HandlerExceptionResolver_ - Spring HandlerExceptionResolver implementations deal with unexpected exceptions that occur during controller execution. A HandlerExceptionResolver somewhat resembles the exception mappings you can define in the web application descriptor web.xml. However, they provide a more flexible way to do so. For example they provide information about which handler was executing when the exception was thrown. Furthermore, a programmatic way of handling exceptions gives you more options for responding appropriately before the request is forwarded to another URL (the same end result as when you use the Servlet specific exception mappings).
Besides implementing the `HandlerExceptionResolver interface`, which is only a matter of implementing the resolveException(Exception,Handler) method and returning a ModelAndView, you may also use the provided `SimpleMappingExceptionResolver` or create `@ExceptionHandler methods`. The SimpleMappingExceptionResolver enables you to take the class name of any exception that might be thrown and map it to a view name. This is functionally equivalent to the exception mapping feature from the Servlet API, but it is also possible to implement more finely grained mappings of exceptions from different handlers. The @ExceptionHandler annotation on the other hand can be used on methods that should be invoked to handle an exception.Such methods may be defined locally within an @Controller or may apply to many @Controller classes when defined within an @ControllerAdvice class.

## Configuration Errors (Fail Fast at Startup)

Use @ConfigurationProperties combined with @Validated so Spring refuses to start if required environment variables are missing or malformed.

```java
@Configuration
@ConfigurationProperties(prefix = "app.external")
@Validated
public class ExternalApiConfig {

    @NotBlank(message = "OPENAI_API_KEY must be set")
    private String openAiApiKey;

    @NotNull
    @Min(100)
    private Integer timeoutMs;

}
```

## Database Errors & Deadlocks

Preventing SQL Injection / Syntax Errors: Use Spring Data JPA method queries or @Query with named parameters (:email). Never concatenate strings.
Retrying Deadlocks (40P01): Use @Retryable from spring-retry on transactional methods that might collide.

```java
@Service
public class InventoryService {

    @Retryable(
        retryFor = { CannotAcquireLockException.class, DeadlockLoserDataAccessException.class },
        maxAttempts = 3,
        backoff = @Backoff(delay = 100, multiplier = 2) // Exponential backoff
    )
    @Transactional
    public void deductStock(Long itemId, int quantity) {
        // DB operations here
    }
}
```

## External Service Errors (Timeouts, Retries & Circuit Breakers)

Use Resilience4j (spring-cloud-starter-circuitbreaker-resilience4j) alongside a properly configured HTTP client (RestClient or WebClient).

```java
@Service
public class PaymentService {

    @CircuitBreaker(name = "stripeService", fallbackMethod = "paymentFallback")
    @Retry(name = "stripeService") // Configured in application.yml for 429s & exponential backoff + jitter
    public PaymentResponse charge(PaymentRequest req) {
        return restClient.post().uri("/charges").body(req).retrieve().body(PaymentResponse.class);
    }

    // Graceful degradation / Fallback when circuit opens
    public PaymentResponse paymentFallback(PaymentRequest req, Throwable t) {
        log.error("Payment service unavailable, queuing for later. Error: {}", t.getMessage());
        return PaymentResponse.queued("Payment is being processed asynchronously");
    }
}
```
