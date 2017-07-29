### Initializing Controller via Extend
You can safely extend the RamenRest Controller that located on :

    Ordent\RamenRest\Controllers\RestController

This controller will give you all 5 basic CRUD method [GET, POST, PUT, DELETE]
    
    class UserController extends RestController{
        protected $model = "\App\User";
        protected $uri = "/users/";
    }

### Initializing Controller via Traits
Or you can also use the available trait for RamenRestController that located on : 
   
    Ordent\RamenRest\Controllers\RestControllerTrait