### Connect your Routes to available Controller method.
Here's the example to routing the url to available method

    Route::get('/users', '\Ordent\RamenRest\Controllers\UserController@getCollection');
    Route::get('/users/{id}', '\Ordent\RamenRest\Controllers\UserController@getItem');
    Route::post('/users', '\Ordent\RamenRest\Controllers\UserController@postItem');
    Route::put('/users/{id}', '\Ordent\RamenRest\Controllers\UserController@putItem');
    Route::delete('/users/{id}', '\Ordent\RamenRest\Controllers\UserController@deleteItem');

Dont forget you can also spoof the put and delete via POST Request with adding _method attributes that have value of either PUT or DELETE