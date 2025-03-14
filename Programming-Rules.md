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
* If needed, return a success or error message only with the return statement in the view, such as:

```
return redirect()->route('object.index')->with('success', 'Object created successfully!');
```

# Models

# Views

# Routes