# Branching Strategy

This project uses the GitFlow Workflow branching strategy. We're going to use these branches:

- main
- develop
- feature/product-order-item
- feature/user
- feature/skincareTest
- feature/category

All developers should work on their assigned branch, and when all functionalities are completed, their branch will merge into develop. When develop is finalized, it will merge into main to give result to the First delivery of the project.

# Controllers

* All methods must specify the return type.  
* Don't specify the return type as a path (e.g. lluminate\Http\RedirectResponse), instead, import `use Illuminate\Http\RedirectResponse;` to write a shorter return type.
* All parameters in a method must have a data type.
* No method name should include the name of the class in their name. (e.g., don't use createObject(), just use create(). )
* Always use the getters and setters specified in the model to interact with an object's attribute.
* All imports must be at the top.
* Do not echo in a method.
* To delete an object, use the destroy method like this: `Object::destroy($id);`
* Always use a $viewData array to send content to a view.
* Before saving a new object, always use their correspondent validate method, implemented in its Model.
* To look for an object with a specific id, always use the findOrFail call, like this: `Object::findOrFail($id);`
* If needed, return a success or error message only with the return statement in the view, for example:

```
return redirect()->route('object.index')->with('success', 'Object created successfully!');
```

# Models

* Always write a comment at the top of the class indicating that model's attributes, like this:

```
/**
     * ATTRIBUTES
     * $this->attributes['id'] - int - contains the object primary key (id)
     * $this->attributes['name'] - string - contains the object name
     * $this->attributes['description'] - string - contains the object description
     * $this->attributes['created_at'] - timestamp - contains the object creation date
     * $this->attributes['updated_at'] - timestamp - contains the object update date
     */
```

* Always add the timestamps attributes to any model you create.
* If required, add your model's validation logic here, like this:

```
public static function validate($request)
    {
        $request->validate([
            'name' => 'required|max:255',
            'description' => 'required',
        ]);
    }
```

* Methods must have a return type, and if the method has parameters, specify the data type.
* Create a getter for every attribute.
* Create a setter for every attribute except for: id, created_at and updated_at.
* If the model is related with other models through a one-to-many or many-to-many relationship, implement `belongsTo` and `hasMany` functions to access the other models.
* Don't use the hasFactory Laravel library unless necessary.

# Views

## General

* Always use blade as the templating engine for the views. Never use plain html.
* Do not open and close PHP tags in the views.
* Always access to the attributes of an object through getters. e.g. `$product->getId()`.

## Extends

* Every view from the folder views except those on admin and layouts folders, extends from `layouts.app`.

## Styles

* CSS styles for the admin are placed in `admin.css`.
* CSS styles for the app are placed in `app.css`.

# Routes

* Every route is associated with a method of a controller.
* All routes must be written in this specific format:

```
Route::get('/', 'App\Http\Controllers\YourController@method')->name('yourClass.method');
```

_Being method index, create, store, delete, or others._

* The personalized url should have a slash at the beginning, followed by a plural of the class' name. For example, '/products':

```
Route::get('/products', 'App\Http\Controllers\ProductController@index')->name("product.index"); 
```

* If there are multiple routes associated with a controller, group them like so:

```
Route::controller(App\Http\Controllers\ObjectController::class)->group(function (): void {
    Route::get('/objects', 'index')->name('object.index');
    Route::get('/objects/create', 'create')->name('object.create');
    Route::post('/objects/store', 'store')->name('object.store');
});
```

# Migrations

* All tables in the class diagram, including the intermediate ones that represent many-to-many relationships, must have their own migration inside the migrations folder.

* All tables must be in the plural form of the corresponding class in the Class diagram. (e.g. create "categories", NOT "category")

* All migrations must be created first from the terminal, using this command, and defining a descriptive name, like so:

`php artisan make:migration create_products_table`

* All migrations must have an up and down method, like this:

```
public function up(): void
    {
        Schema::create('yourTable', function (Blueprint $table): void {
            $table->id();
            $table->string('attribute');
            $table->timestamps();
        });
    }

public function down(): void
    {
        Schema::dropIfExists('yourTable');
    }
```

* Both methods must have the return type.

# Lang

All texts in the project must be in the `lang` folder, and imported when necessary in the controllers and views.