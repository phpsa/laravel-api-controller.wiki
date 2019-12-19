For this tutorial we will be making use of the following (you can substitute your own tools for the most)

1. [Docksal](https://docksal.io/)
2. [Postman](https://www.getpostman.com/) for api testing
3. [Laravel 6.x](https://laravel.com/)
4. [Laravel Passport](https://laravel.com/docs/6.x/passport)
5. [This Package](https://github.com/phpsa/laravel-api-controller) (Duh)
6. [React Admin](https://marmelab.com/react-admin/) - for our visual site

Perhaps more as we build. this tutorial will be broken down into smallish steps that can be done pretty quickly.

### Getting Started:

1. Outside of the scope of this tutorial (and can be skipped if you use a different dev environment) Install Docksal & Postman on your machine
2. Setup your dev environment and install laravel: `composer create-project --prefer-dist laravel/laravel apitutorial`


?. Install Passport
?. Configure Passport
 -- Optionally -- api headers middleware ?
?. Seed admin User
?. Oauth + Secrets
?. Setup in postman (optinally extra postman package to get initial api points)
?. Install api-controller package.

---- End Part 1

--- start Part 2
?. - setup Users Endpoint to map to users model
?. - add Policy for security
?. - Add Resource for response
?. - Add Request for Validation
?. - Add Scope for extra scope
?. by this point should have a basic CRUD group.
?. -- Custom Endpoint -- Me - for own profile

--- end Part 2
