Securing your api need not be a nightmare:

1) Lets lock this down to your authenticated users only: edit the api.php routes file and alter
```php
Route::group(['namespace' => 'Api',]
```
to
```
Route::group([
'namespace' => 'Api',
'middleware' => ['auth:api'],
]
```
Now try hit your list endpoint again -- you should see:
```json
{
    "message": "Unauthenticated."
}
```
if you get a bad error stating login endpoint not found, make sure to add
`Accept: application/json` to your request headers.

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