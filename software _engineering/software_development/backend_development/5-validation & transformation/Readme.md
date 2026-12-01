# Validations & Transformations.

Validations and transformations are not a single feature you install. They are a set of rules and guidelines you keep in mind while designing your APIs. Almost everything about them traces back to two goals, and those two goals are the lens through which every later decision is made:

1. Data Integrity - Whatever data finally reaches your business logic and your database is in the exact shape your application expects, correct fields, correct types, correct ranges, correct meaning.
2. Security - Untrusted input from the outside world is never allowed to drive your system into an unexpected, unhandled state. The server stays defensive about everything that crosses its boundary.

Validation answers "is this data in the exact format my API expects?" Transformation answers "how do I reshape this data into the format my service layer wants?" They run together, at the front door, before anything important happens.

## Validations

Validation and Error Handling are fundamental challenges every developer faces, whether working with HTTP requests, task queues, event processing, or asynchronous communication between system components.

The validation boundary covers every kind of data a client can push at the server, not just the request body. All of the following must be treated as untrusted until proven otherwise:

- JSON payloads: the body of a POST / PUT / PATCH request.
- Query parameters: e.g. ?page=2&limit=20.
- Path parameters: e.g. the 5 in /users/5.
- Headers: anything the client sets on the request.

_The Three Layers_ - To pinpoint where validation happens you first need the standard mental model of a backend: three stacked layers, each with one job. A request travels down the stack and the response travels back up.

- `Repository Layer` - Deals only with the database, connections, queries, inserts, updates, deletes. It does not care why a row is being written, only that it is. Works against a relational DB (Postgres), Redis, or any other persistent store.
- `Service Layer` - The business logic. A single service method may call one or more repository methods, send push notifications, email users, store data, fire a webhook, everything an API is expected to actually do.
- `Controller Layer` - The HTTP-facing entry point. It owns everything HTTP: which status code to return, the response format, and, crucially, the validations. It receives client data, calls the matching service method, and returns whatever that method gives back.

The reason controller and service are deliberately separated is to keep HTTP concerns (error codes, success codes, response shape, validation) in one place, and pure business logic in another. The controller calls the service; the service may or may not call the repository, depending on what the request needs.

```
      CLIENT       ----------->  CONTROLLER LAYER
JSON/query/path/headers       HTTP concerns/status code/response shape
                               <VALIDATION & TRANSFORMATION live here>
                                           |
                                           |
                                    SERVICE LAYER
                            Business logic / email / notifications /webhooks/ orchestrations
                                           |
                                           |
                                    REPOSITORY LAYER
                            DB Connections / queries / insert / update / delete
                                           |
                                           |
                                       DATABASE
```

Validation & Transformation is the only layer that touches raw data.Validation is pinned to the top of the controller.

_The Request Lifecycle_ - A request does not magically appear inside your controller method. It arrives, gets route-matched, and only then is the controller method assigned to that route invoked. That ordering is the key to placing validation correctly.

1. `Data arrives`. A client opens an HTTP connection and sends a request, typically a JSON payload, plus query and path parameters and headers.
2. `Route matching runs`. The router compares the incoming path against its patterns and selects the controller method registered for the matched route.
3. `Validation & transformation pipeline fires`. Before any significant logic runs, the matched controller passes the raw data through the pipeline.
4. `Business logic runs`. Only if the data passed does the controller call the service method.
5. `Service -> repository`. The service executes logic, optionally calling repository methods that hit the database.
6. `Response travels back up`. Whatever the service returns is handed to the controller, which returns it to the caller over the HTTP connection.

```
  CLIENT  -------> ROUTE MATCHING ----> VALIDATION & TRANSFORMATION -----> CONTROLLER ----> SERVICE
sends request                                       |                       business path
                                                    |
                             <----------------------|
                                on failure -> 400 Bad Request, never reaches service
```

_The Execution Point_ - Validation and transformation happen at exactly one point: inside the controller layer, immediately after the route is matched and before any service method is called or any business logic runs. Concretely it is implemented as a reusable middleware or utility function that you hand a schema: the description of what the data should look like, and it walks every field of the incoming payload against that schema.

Validating at the entry point guarantees the system never carries an unexpected state any deeper than the front door. Bad data is rejected while it is still cheap to reject, before database connections open, before emails queue, before any side effect fires.

**Type Validation** -

1. `Syntactic Validation` - The validation algorithm checks the shape of the value:
   - Email: a local part, then the @ character, then a domain made of a name plus a top-level domain (.com, .co.in, .org, ...). There are thousands of valid TLDs; the structure is what gets checked.
   - Phone number: a country code followed by the right number of digits for that country (e.g. a country code then a 10-digit number).
   - Date: must match the expected structure, e.g. YYYY-MM-DD (year, then month, then day).

Even a client that hits the API blind, with an empty payload, gets back the list of required fields and their expected shapes. When the API docs are missing or out of date, the validation error messages themselves are a perfectly good way to discover what the endpoint demands.

2. `Semantic Validation` - The type is right and the syntax is right, but does the value make sense in the real world? Semantic checks encode domain logic:
   - A date of birth cannot be in the future, if today is 2025-01-11, a DOB of 2025-01-13 is nonsense even though it is a perfectly valid date.
   - An age of 365 (or 430) does not make sense, at least not yet. A reasonable human age range is roughly 1 to 120.

3. `Complex / Dependent Validation` - The most powerful flavor: a field's rules depend on other fields. The pipeline can encode arbitrary cross-field logic:
   - Password confirmation: passwordConfirmation must exactly match password; and password must be at least 8 characters. Two different strings yield "passwords don't match"; a 6-character password yields "string must contain at least 8 characters".
   - Conditional requirement: partner is optional when married is false, but the moment married is true the partner name becomes required: "partner name is required when married is true".

## Transformations

`Transformation` means executing operations on the incoming data to convert it into a desirable format, either before validation (so it can pass) or after it (to ready it for the service layer). The textbook case is pagination query parameters.
Consider GET /bookmarks?page=2&limit=20 with these requirements:

page, a number, greater than 0 and less than 500.
limit, a number, greater than 0 and less than 10,000 (at most 10,000 records returned at a time).

Query parameters are always strings by default. Every value in the query string arrives at your server as a string, they have no other native type. So page arrives as the string "2", not the number 2. Validation that demands a number fails on its very first check, even though the client did nothing wrong, strings are simply how query params work.
The fix is not to error. It is the server's responsibility to cast the string into a number first. "Casting" is forcing one data type to become another. Cast "2" -> 2, then run the numeric validations. That casting step is the transformation.

_Transformation as Normalization_ - Transformation also cleans up data after it validates, reshaping it into what the service layer prefers. The server quietly normalizes the payload before doing anything with it:

- An email sent with mixed case, Test@TEST.com, comes back stored as all-lowercase test@test.com.
- A phone string gets a + prefix injected before it.
- A date gets recomputed into the canonical format the backend expects.

## Combined Pipeline

In practice validations and transformations are paired into a single pipeline. The reason is locality: the entire "input data layer", every requirement and every operation performed on incoming data before any business logic runs, lives in one place. You never have to hunt across files to discover what an endpoint expects or what it quietly does to the data. The pipeline can transform -> validate, or validate -> transform, in either order, as the requirements demand.

```
transform ----> validate -----> transform
```

## Frontend vs Backend Validation

A common and dangerous mistake is treating frontend validation as a replacement for backend validation. They are not interchangeable, they serve different purposes, and you need both for every API.

`Frontend` - For UX - A web form validates as the user types and on submit, giving immediate, friendly feedback ("that doesn't look like an email") before any API call is made. Its entire job is user experience. It is not about security or data integrity.
`Backend` - For Security - Server-side validation is mandatory and exists for security and data integrity. It does not matter what the client is or whether the client validated at all, the server must be as strict and specific as possible on its own.

When the backend receives data from the frontend/third-party API or script, the `Never Trust User Input` principle is the foundation of security. Backend data validation is a multi-layered process where each stage serves its purpose:

- Framework — The first filter checks request structure, including data types, required fields, and basic formats (e.g., email validity via regex).
- Domain Layer (DDD) — Here, data is validated against business logic. For example, you can’t create an order with a past date, even if it’s technically correct. Such rules are encapsulated within Entities or Aggregates to maintain domain integrity.
- ORM — Libraries like Doctrine or ActiveRecord ORM provide validation at the object model level. They check data formats, type compliance, and business rules before executing database queries. For example, validating an email format or checking value ranges. ORM also protects against SQL injections through prepared statements and input data escaping.
- Database — The last line of defense for data protection. Here, built-in database constraints come into play: CHECK, UNIQUE, FOREIGN KEY, as well as triggers and stored procedures. These mechanisms ensure data integrity regardless of the application code. For example, a CHECK (price > 0) at the database level guarantees that a product with a negative price will not be saved, even if all previous validation layers missed the error.
- Security — Specialized checks: HTML tag sanitization (against XSS), CSRF token validation, access authorization. These mechanisms are often built into middleware or API gateway filters.

Example workflow: A user submits birthdate 2077–01–01.

- Framework validates the date format (correct).
- Domain layer rejects it as a future date.
- If missed, the database triggers a `BEFORE INSERT` check comparing the date with the current time.

_Framework_ - First Validation Level: Framework-Level Protection - Framework-level validation prevents invalid data from breaking through to your business logic, keeping your code clean and your users protected.
Validation in frameworks follows different architectural patterns, but the goal remains the same: isolate raw data from business logic.

Backend validation approaches fall into three main patterns depending on the language and framework: schema-based, decorator/annotation-based, and built-in declarative rules.

1. JavaScript / TypeScript - Express / Fastify - `Zod`, `Joi`, or `express-validator` - Defines schemas or middleware chains that parse and reject bad payloads before hitting route handlers.
2. TypeScript - NestJS - `class-validator + Pipes` - Uses decorators (e.g., @IsEmail(), @Min(10)) directly on Data Transfer Object (DTO) classes.
3. Python - FastAPI - `Pydantic` - Uses standard Python type hints on models to automatically validate, parse, and serialize request data.
4. Python - Django / DRF Django - `Forms / DRF Serializers` - Uses declarative class fields and validate\_<field>() methods tied closely to database models.
5. PHP - Laravel - `Form Requests / $request->validate()` - Uses pipe-delimited string rules (e.g., 'email' => 'required|email|unique:users').
6. Java / Kotlin - Spring Boot - `Jakarta Bean Validation (Hibernate)` - Uses annotations (e.g., @NotNull, @Size) on POJOs/DTOs, triggered via @Valid in controllers.
7. C# - ASP.NET Core - `Data Annotations / FluentValidation` - Uses attributes on models ([Required], [Range]) or separate fluent rule classes for complex logic.
8. Go - Gin / Fiber / Echo - `go-playground/validator` - Uses struct tags (e.g., json:"email" binding:"required,email") evaluated at runtime via reflection.
9. Ruby - Ruby on Rails - `Active Record Validations` - Defines rules inside the model class (e.g., validates :email, presence: true, uniqueness: true).

Core Validation Patterns:-

- Schema-First (Node.js, Python). Libraries like Zod and Pydantic act as a single source of truth. They validate incoming JSON at runtime while automatically inferring static types for your IDE and compiler.
- Annotations & Decorators (Java, C#, NestJS, Go). Rules live directly alongside property definitions on DTOs or structs. This keeps data shapes and constraints in one place, though complex cross-field rules can get verbose.
- Framework-Integrated (Laravel, Rails, Django). These frameworks bundle validation tightly with their request lifecycles and ORMs, making database checks (like checking if an email is already taken) trivial out of the box.
