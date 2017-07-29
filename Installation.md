### Install via Composer
    composer require ordent/ramenrest
right now you need to add `"minimum-stability" : "dev"` in your `composer.json`

### Update Service Provider
    Ordent\RamenRest\Providers\RamenRestProvider::class
Dont forget that its located at `config/app.php`

### Optional : Add Environment for immediate example in your .env file
    RAMEN_REST_DEFAULT_USER=true
It will trigger all the routes available for `\App\User` model, you can easily trigger it via `/users [GET, POST, PUT, DELETE]`