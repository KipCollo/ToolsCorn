# HTTP Requests & HTTP Responses

## HTTP Requests

Laravel's Illuminate\Http\Request class provides an object-oriented way to interact with the current HTTP request being handled by your application as well as retrieve the input, cookies, and files that were submitted with the request.

**Interacting With The Request** -

_Accessing the Request_ - To obtain an instance of the current HTTP request via dependency injection, you should type-hint the Illuminate\Http\Request class on your route closure or controller method. The incoming request instance will automatically be injected by the Laravel service container:

```php
class UserController extends Controller
{
    public function store(Request $request): RedirectResponse
    {
        $name = $request->input('name');
    }
}
```

The service container will automatically inject the incoming request into the closure when it is executed:

```php
Route::get('/', function (Request $request) {
    // ...
});
```

`Dependency Injection and Route Parameters` - If your controller method is also expecting input from a route parameter you should list your route parameters after your other dependencies. For example, if your route is defined like so:

```php
Route::put('/user/{id}', [UserController::class, 'update']);
```

You may still type-hint the Illuminate\Http\Request and access your id route parameter by defining your controller method as follows:

```php
class UserController extends Controller
{
    public function update(Request $request, string $id): RedirectResponse{ }
}
```

_Request Path, Host, and Method_ -The Illuminate\Http\Request instance provides a variety of methods for examining the incoming HTTP request and extends the Symfony\Component\HttpFoundation\Request class.

`Retrieving the Request Path` - The path method returns the request's path information. So, if the incoming request is targeted at http://example.com/foo/bar, the path method will return foo/bar:

```php
$uri = $request->path();
```

## HTTP Responses

**Creating Responses** -

`Strings and Arrays` - All routes and controllers should return a response to be sent back to the user's browser. Laravel provides several different ways to return responses. The most basic response is returning a string from a route or controller. The framework will automatically convert the string into a full HTTP response:

```php
Route::get('/', function () {
    return 'Hello World';
});
```

In addition to returning strings from your routes and controllers, you may also return arrays. The framework will automatically convert the array into a JSON response:

```php
Route::get('/', function () {
    return [1, 2, 3];
});
```

`Response Objects` - Typically, you won't just be returning simple strings or arrays from your route actions. Instead, you will be returning full Illuminate\Http\Response instances or views.
Returning a full Response instance allows you to customize the response's HTTP status code and headers. A Response instance inherits from the Symfony\Component\HttpFoundation\Response class, which provides a variety of methods for building HTTP responses:

```php
Route::get('/home', function () {
    return response('Hello World', 200)
        ->header('Content-Type', 'text/plain');
});
```

`Eloquent Models and Collections` - You may also return Eloquent ORM models and collections directly from your routes and controllers. When you do, Laravel will automatically convert the models and collections to JSON responses while respecting the model's hidden attributes:

```php
Route::get('/user/{user}', function (User $user) {
    return $user;
});
```
