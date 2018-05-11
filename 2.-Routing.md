# Basic Routing
The most basic Codegea routes accept a URI and a Closure, providing a very simple and expressive method of defining routes:
```php
Route::get('foo', function () {
    return 'Hello World';
});
```