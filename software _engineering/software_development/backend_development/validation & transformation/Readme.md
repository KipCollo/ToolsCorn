# Validations & Transformations.

Validations and transformations are not a single feature you install. They are a set of rules and guidelines you keep in mind while designing your APIs. Almost everything about them traces back to two goals, and those two goals are the lens through which every later decision is made:

1. Data Integrity - Whatever data finally reaches your business logic and your database is in the exact shape your application expects, correct fields, correct types, correct ranges, correct meaning.
2. Security - Untrusted input from the outside world is never allowed to drive your system into an unexpected, unhandled state. The server stays defensive about everything that crosses its boundary.

## Validations

Validation and Error Handling are fundamental challenges every developer faces, whether working with HTTP requests, task queues, event processing, or asynchronous communication between system components.

The validation boundary covers every kind of data a client can push at the server, not just the request body. All of the following must be treated as untrusted until proven otherwise:

- JSON payloads: the body of a POST / PUT / PATCH request.
- Query parameters: e.g. ?page=2&limit=20.
- Path parameters: e.g. the 5 in /users/5.
- Headers: anything the client sets on the request.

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
