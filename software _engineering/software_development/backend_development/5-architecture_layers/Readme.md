# Handlers(Controllers), Services, Repositories, Middlewares & Request Context

HTTP request travels inside your server, through routing, the three architectural layers, the middleware chain, and the request context that ties it all together.
Everything begins with two participants talking over HTTP: a client (a browser, a mobile app, another service) and a server. The client sends a request; the server eventually sends back a response.

**The Request Lifecycle Inside the Server** - From the moment a request reaches the server until the moment a response is returned, a great deal happens. We call this the request lifecycle.
When a frontend client sends a request to the backend:

1. It hits the port (e.g., localhost:8080).
2. The router identifies the matching route.
3. The router delegates it to a handler (or controller).
4. The handler processes the request in Service, and sends the response.

```
Entry Point(OS forwards: 3000) ----> Routing(/users/:id -> fn) ----> Handler/Controller ---> service ---> repository ---> database
```

_Entry Point & Routing_ - When a request arrives, the operating system forwards the HTTP request to whichever port your server is listening on, :3000, :4000, or any port you configured. The point where your server first receives that request is its entry point. Your server is always listening on that port, and that listening is how it picks up incoming requests.

`Routing` - Immediately after the entry point comes routing. A server exposes many routes, /users, /users/123, dynamic routes like /users/:id, and so on. The routing algorithm inspects the incoming request's method and path and maps it to a particular handler: a predefined function responsible for that route.
`A handler (also called a controller)` is any function you have predefined to handle the requests for a given route. Routing's whole job is to decide which handler runs for which incoming request.

Once routing picks a handler, we encounter the three-part structure at the heart of a well-organized backend: handlers (controllers), services, and repositories
The reason for the three layer is:- There is no hard requirement to separate them. You can do everything in one handler. The separation is a design pattern: a choice that buys you real benefits:

- Your codebase becomes scalable as it grows.
- It is more maintainable over time.
- It is easier to add features without breaking unrelated parts.
- It is easier to debug because each layer has one clear responsibility.

This is the principle of separation of concerns.

```
   Handler       ---------------------->  Service    -------------------------> Repository
 controller                               business logic                          databse
data in/out validate status code        processing orchestrate no HTTP          build query, read/write one job each
```

_The Controller / Handler Layer_ - The handler is the entry point for a route once routing has matched it. Its overarching job is to control the flow of data: from the client into the server, and from the server back to the client. Crucially, in nearly every framework and language, your handler is given two things by the runtime itself.

- `The request object` - Carries everything the client sent: method, path, headers, query parameters, body. You do not create it, Go, Express, Flask, etc. hand it to you on every request.
- `The response object` - The handle through which you set status codes, modify response headers, and send the body back. Also provided automatically, you receive it, you don't construct it.

With those two objects in hand, the handler runs through a precise, ordered workflow.

1. `Data Extraction` - Pull the relevant data out of the request object. What you pull depends on the method: GET → query parameters; POST / PUT / PATCH → the request body; DELETE → usually nothing, sometimes a body.
2. `Binding (Deserialization)` - The body arrived as a JSON string because JSON is a serializable format that travels well across the front-end/back-end boundary. The handler deserializes it into the language's native type, a Go struct, a Python dict/class, a Rust struct. Frameworks call this binding. If it fails, halt immediately and return 400 Bad Request.
3. `Validation` - Confirm the data matches the expected shape: mandatory fields present, types correct, no malicious payloads. Validate everything from an external client, path params, query params, and body, and be as specific as possible.
4. `Transformation` - Optionally reshape the validated data for the convenience of downstream layers, for example, injecting default values
5. `Delegation` - Pass the clean, validated, transformed data (plus context like the authenticated user ID) down to the Service layer.
6. `Sending the Response` - When the service returns, choose the correct status code and send the final response back to the client.

_The Service Layer_ - The service layer is where the actual processing: the business logic, happens. The single most important rule governs it:- The service layer should know absolutely nothing about HTTP. No request/response objects, no status codes, no validation concerns. If you glance at a service method, you should not be able to tell it's used in an API at all. It is just a function: data in, processing, data out.

This isolation is what keeps the system decoupled. The service decides what to do; the handler decides how to report it over HTTP. That is where we draw the responsibility line.

`Orchestration` - A single service method can do a great deal. It can call one or several repository methods and merge their results, make external API calls, send emails, fire notifications, anything the business operation requires. This coordinating role is called orchestration: the service stitches together data from multiple sources and returns a single clean result to the handler. A service that only sends an email may never touch the repository at all.

Common Responsibilities:-

1. Process validated data from handlers.
2. Invoke repository methods for data retrieval.
3. Aggregate or orchestrate data from multiple sources.
4. Return structured output back to handlers.

_The Repository Layer_ - The repository (or database) layer has a single concern: talking to the database. It receives data from the service, constructs the database query: for inserting, filtering, or sorting, runs it, and returns the raw result back up to the service.

A repository method should do one thing and return one kind of data. Do not write a single method that, depending on an optional parameter, returns either one book or all books. Instead write two distinct methods: FindAllBooks() and FindBookByID(id).

Putting the layers together, here is the complete round trip for a single API call, say GET /books:

1. Binding - The handler extracts data from the request object and deserializes it into the native format.
2. Validation & Transformation - The handler validates the data and injects defaults / reshapes as needed.
3. Service call - The handler delegates to the service, which performs the real processing, calling the repository for any database work.
4. Result returns - The repository returns rows to the service; the service returns a clean result to the handler.
5. Response - The handler picks the status code and sends the response. 200 / 201 / 204 on success; 400 for client error; 500 for server error.

**Middlewares** - Between the entry point and routing, between routing and the handler, and between the handler and the response, there are boundaries: points where extra functions can run. The functions that run in those gaps are `middlewares`. The name is literal: they execute in the middle of the other execution contexts.

Middlewares are optional. There may be many, or none at all; a request can flow straight from routing to the handler. You add them only when a requirement calls for one.

A middleware is essentially a special kind of handler. Like a normal handler it receives the request object and the response object from the runtime, so it, too, can read values from the request, modify the response headers, and even send a response back to the client directly. But it receives a third thing as well

`The next() Function` - The third thing a middleware receives is next, a function. Calling next() passes execution to the next context: whether that's the next middleware, the routing step, or the final handler. It's how the request crosses from one boundary to the next.

1. Do its work, then call next() to continue the chain.
2. Not call next() and instead send a response immediately: short-circuiting the request before it ever reaches the handler. This early exit is exactly why a failed auth check or a tripped rate limit can stop a request cheaply.

Because a middleware has both the request and response objects, it can read and modify the request, and it can terminate the request right where it stands by returning a response. That is the full extent of a middleware's power.

A backend may serve thousands or millions of requests and expose hundreds of endpoints. Common operations, security, logging, authentication, parsing, compression, need to run for every request. Without middleware you would duplicate that code in every handler. Even extracting a helper function still forces you to call it in every handler. Middleware centralizes the common logic and applies it automatically across the chain.

Each middleware uses next() to pass execution to the one after it, so the request flows through them sequentially, in the order you register them. That order is not cosmetic, it changes behavior.
The sharpest example is global error handling, which is typically placed last. Because the request flows in one direction, a middleware can only catch errors that originate upstream of it. If you placed the error handler in the middle, an error thrown later in the handler would flow past it and never be caught. Position it last and it can capture errors from anywhere earlier in the chain.

CORS first (reject foreign origins as early as possible) → logging → authentication → application-specific checks → handler → global error handling last. Spend real time deciding this order for your app.

_Common Middlewares_ - Each of the following qualifies as a middleware for the same two reasons: it must run for every request, and it needs to read the request and/or modify the response.

1. `CORS` - Browsers enforce a same-origin policy: a web app at example.com may only access resources from example.com unless the remote server sends the right headers. The CORS middleware reads the request's origin (provided automatically by the runtime); if it matches an allowed front-end origin, it adds the appropriate response headers so the browser won't block the response, then calls next(). If not, it omits the headers and the browser blocks it by default. Placed early.
2. `Security headers` - Sets headers like Content-Security-Policy on every response, then forwards to the next middleware.
3. `Authentication` - Extracts a token (JWT, session ID, etc.) from headers or payload and verifies it. On failure, it returns 401 Unauthorized immediately and terminates the request, no handler, no further middleware. On success, it extracts the user's details (user ID, role, permissions) and stores them in the request context before calling next().
4. `Rate limiting` - Tracks how many requests an IP made within a window you define (e.g. 30 calls in 2 seconds). Over the threshold, it returns 429 Too Many Requests to protect server resources; under it, it calls next().
5. `Logging & monitoring` - Records request details, path, method, query params, body, to the terminal or a log file for debugging, reporting, and auditing.
6. `Global error handling` - Catches any unstructured error from anywhere upstream, decides whether it is a client (4xx) or server (5xx) error, and returns a clean, structured message (often with a message and an error code the front end can map to a friendly message). Placed last.
7. `Compression` - Compresses large responses (e.g. gzip) so they travel efficiently; modern browsers transparently decompress them back into a usable format.
8. `Data parsing` - Serialization/deserialization, and even validation/transformation, can be delegated to a middleware (e.g. a body parser) so handlers don't repeat it. This is exactly why Node's json() body parser means JSON is already a JS object by the time a handler runs.

**Request Context** - The auth middleware just did something subtle: it stored the user ID and role somewhere so that a later handler could read them. That "somewhere" is the request context.
`request context` is A piece of storage or state: usually a simple key–value store, that is scoped to a single HTTP request. Every request gets its own context; it does not leak into other requests. Every framework in every language (Node, Go, Python) ships some implementation of this concept; the mechanics differ, the idea is the same.

It exists because a request passes through many isolated function boundaries: CORS, logging, routing, auth, permission checks, the handler, the error handler. The context gives all of them a shared place to read and write state without tightly coupling them, without one middleware having to explicitly pass values into the next by hand.

```
auth MW             Logging             perm check          handler         error MW
   |                    |                   |                   |               |
   |                    |                   |                   |               |
|------------------------------------------------------------------------------------|
|    REQUEST CONTEXT - shared key-value state, scoped to this one request            |
|        user_id,role,request_id, deadline                                           |
|____________________________________________________________________________________|
```

_Request tracing_ - An early middleware can generate a unique ID (a UUID) and save it in the context. For the entire lifecycle of that request, every log line can include this ID, and any outbound calls to other microservices can forward it in a header like X-Request-ID. When you later audit your logs to debug a problem, that single ID lets you trace one request across every service it touched: where it started and everywhere it went.

_Cancellation, abort signals & deadlines_ - The request context is also the standard place to carry cancellation signals and deadlines. If a client disconnects or a deadline passes, those signals propagate to downstream external calls, so a service never hangs perpetually waiting on work that no longer matters. In Go this is the built-in context.Context with WithTimeout; in Python it surfaces as timeouts / cancellation tokens passed along the call chain.

A request enters at the entry point, flows through an ordered chain of middlewares and routing, lands in a handler that validates and transforms the data, delegates to a service that orchestrates the business logic, which calls repositories for database work, all while a per-request context carries identity, a trace ID, and deadlines alongside it. The result climbs back up, and the handler chooses a status code and sends the response. That is the full request lifecycle.

**Language Implementations** -

1. _Annotation & Decorator-Driven (Spring Boot, NestJS, ASP.NET Core)_:- In these frameworks, class metadata (annotations/decorators) defines the layer, and a Dependency Injection (DI) container automatically wires them together at startup.
   - `Java (Spring Boot)` -
     - Routing + Controller: Encapsulated together via @RestController and @RequestMapping("/users") directly on the class and methods (@GetMapping("/{id}")).
     - Middlewares: Implemented as Filters (OncePerRequestFilter) or Interceptors (HandlerInterceptor), registered globally via configuration classes or annotations.
     - Service: Marked with @Service. Injected into the controller via constructor injection.
     - Repository: Marked with @Repository (often extending JpaRepository), handling database queries and injected into the service.
   - `TypeScript (NestJS)` -
     - Routing + Controller: Encapsulated together using @Controller('users') and @Get(':id').
     - Middlewares: Classes implementing NestMiddleware (with a use(req, res, next) method) or Guards / Interceptors, bound inside a @Module().
     - Service & Repository: Both are marked with @Injectable(). NestJS doesn't have a separate @Repository decorator; repositories are simply @Injectable() classes (or ORM entities injected via @InjectRepository()).

2. _Directory & Convention-Driven (Laravel, Ruby on Rails, Django)_ - In these frameworks, where you put the file and how you name it determines its role. Routing is centralized in dedicated route files rather than inside the controller.
   - `PHP (Laravel)` -
     - Routing: Centralized in dedicated files (routes/api.php or routes/web.php), mapping URLs to controller methods: Route::get('/users/{id}', [UserController::class, 'show']);.
     - Middlewares: Stored in app/Http/Middleware/, registered in bootstrap/app.php (Laravel 11+) or app/Http/Kernel.php, and attached directly to routes (->middleware('auth')) or controller constructors.
     - Controller: Stored in app/Http/Controllers/. Validation is often extracted into a Form Request class (app/Http/Requests/), which validates the payload before the controller method even executes.
     - Service & Repository: Laravel does not ship with app/Services or app/Repositories folders by default (it favors the Active Record pattern via Eloquent Models in app/Models/). In larger apps, developers manually create app/Services/ and app/Repositories/ and bind interfaces to implementations inside app/Providers/AppServiceProvider.php.
   - `Python (Django)` -
     - Routing: Centralized in urls.py (path('users/<int:id>/', views.get_user)).
     - Middlewares: Standard classes/functions listed sequentially in settings.py under the MIDDLEWARE = [...] array.
     - Controller (called "Views"): Lives in views.py.
     - Repository (called "Models/Managers"): Lives in models.py, where custom query logic is placed on models.Manager subclasses rather than a separate repository layer.

3. _Explicit & Code-Driven (Go, Express.js, FastAPI)_ - These ecosystems impose zero directory or annotation rules for Services and Repositories. You wire the layers manually using functions, structs, or dependency functions.
   - `Go (Standard net/http / Chi / Gin)` -
     - Directory Structure (Community Standard): Typically organized into internal/handler/, internal/service/, and internal/repository/.
     - Routing: Defined explicitly in main.go or a router setup file (r.Get("/users/{id}", userHandler.GetUser)).
     - Middlewares: Higher-order functions wrapped around the router (r.Use(LoggingMiddleware)).
     - Wiring (No Magic): In main.go, you manually instantiate and chain the layers:go
   - `Python (FastAPI)` -
     - Routing + Controller: Encapsulated together via decorators (@router.get("/users/{id}")) in files commonly placed under app/routers/ or app/api/.
     - Middlewares: Added via @app.middleware("http") or app.add_middleware(...).
     - Service & Repository Wiring: Uses Function Dependency Injection (Depends()). Instead of class annotations, you pass a factory function into the route handler:python
   - `JavaScript / TypeScript (Express.js)` -
     - Directory Structure (Community Standard): Typically organized manually into routes/, middlewares/, controllers/, services/, and repositories/.
     - Routing: Separated into express.Router() files (router.get('/users/:id', authMiddleware, userController.getUser)), where route-specific middlewares are chained inline before the controller.
     - Middlewares: Functions with the (req, res, next) signature registered sequentially via app.use(). Global error handling uses a 4-argument signature (err, req, res, next) placed last.
     - Controller / Handler: Functions receiving (req, res, next) that extract inputs, attach/read request context directly on req (e.g., req.user), call the service, and send the HTTP response.
     - Service & Repository: Plain JS/TS modules or classes with zero framework decorators, wired together via standard import/require statements or manual constructor injection.
