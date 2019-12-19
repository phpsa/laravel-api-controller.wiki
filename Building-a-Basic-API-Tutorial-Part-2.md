# Setting up or first api endpoints

In this section we are going to setup our first api endpoints - boilerplating them quickely, we will then later look at securing and adding additional methodology:

1. install the api controller: `composer require phpsa/laravel-api-controller`
2. publish the config file to set your modules folder. `php artisan vendor:publish --provider="Phpsa\LaravelApiController\ServiceProvider" --tag="config"`
I tend to store all my Models in a model subfolder (including my user one) - you may decide to do this differently.

3 add to your routes/api.php file (at the bottom)
```php
Route::group(['namespace' => 'Api',], function () {
    
});
```
4. Lets create our first api endpoint: `php artisan make:api User`
Once that is run you should find the following:
* your api.php routes file will now contain:
```php
Route::group(['namespace' => 'Api',], function () {

    Route::apiresource('users', 'UserController')->only(['index','store','destroy','show','update']);
});
```
* a new controller file at App\Http\Controllers\api\UserController.php





 -- Optionally -- api headers middleware ?
5. Seed admin User
6. Oauth + Secrets
7. Setup in postman (optinally extra postman package to get initial api points)
8. Install api-controller package.

---- End Part 1

--- start Part 2
1. - setup Users Endpoint to map to users model
2. - add Policy for security
3. - Add Resource for response
4. - Add Request for Validation
5. - Add Scope for extra scope
6. by this point should have a basic CRUD group.
7. -- Custom Endpoint -- Me - for own profile

--- end Part 2

--- start part 3 (advanced extras)
1. -- joins