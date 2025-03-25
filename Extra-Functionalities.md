# Description
These are the additional functionalities our app has:

1. **Download Order as PDF**: After completing a purchase, users will have the option to download a PDF summary of their order. This document includes essential details such as the customer name, order date, delivery date, list of purchased products, quantities, prices, and the total amount. The feature uses a pre-designed Blade view and the DomPDF package to generate a well-formatted file. This functionality allows users to easily keep a digital or printed record of their skincare or makeup purchases for future reference.

2. **Search Products by Category**: Users can search for products by general categories like makeup or skincare, or explore specific subcategories such as blush, eyeshadow, or moisturizer. This flexible search system improves the user experience allowing a quick and personalized navigation based on their preferences.  

3. **View Top 4 Best-Selling Products**: A dynamic ranking will display the top four best-selling products on the platform. This list will automatically update based on completed sales, helping to highlight the most popular items and allowing users to easily identify the most trending products.  

4. **View the 3 Newest Products**: The page will showcase the three newest products using the "created_at" attribute to sort and display recent additions to the plataform. This feature helps users quickly discover the latest items, keeping them updated about new arrivals in makeup and skincare.

5. **Generate Skincare Routine**: The platform will generate a personalized skincare routine based on the user’s responses to a skincare test and the recommended products. This feature uses artificial intelligence to analyze user preferences, skin type, and product recommendations to create a detailed step-by-step skincare routine including cleansing, moisturizing, sun protection, and other essential steps. Users will receive tailored guidance to improve their skincare regimen effectively.


# Implementation
### 1. **Download Order as PDF**
- **Controller:** `app/Http/Controllers/OrderController.php`

🔎 **Line 76** - Method `downloadPdf()`
  ```php
  public function downloadPdf(int $id): Response
  ```

- **Views:** `resources/views/order/pdf.blade.php`
Creates outline in pdf - The entire view for this functionality is in `resources/views/order/pdf.blade.php`

- **Routes:** `routes/web.php`

🔎 **Line 38** 
  ```php
  Route::get('/orders/{id}/pdf', 'downloadPdf')->name('order.pdf');
  ```

### 2. **Search Products by Category** 

- **Controller:** `app/Http/Controllers/ProductController.php`

🔎 **Line 47** - Method `searchByCategory()`
  ```php
  public function searchByCategory(Request $request): RedirectResponse|View
  ```

- **Views:** `resources/views/product/index.blade.php`
 
🔎 **Line 21** 
  ```php
<form action="{{ route('product.searchByCategory') }}" method="GET">
  ```
- **Routes:** `routes/web.php`

🔎 **Line 21** 
  ```php
  Route::get('/products/searchByCategory', 'searchByCategory')->name('product.searchByCategory');
  ```
    
### 3. **View Top 4 Best-Selling Products**

- **Controller:** `app/Http/Controllers/HomeController.php`

🔎 **Line 17** - `$topProducts = Product::bestSellers();`
  ```php
  public function index(): View
  ```

- **Views:** `resources/views/home/index.blade.php`

🔎 **Line 53** 
  ```php
@foreach ($viewData["topProducts"] as $product)
  ```

- **Routes:** `routes/web.php`

🔎 **Line 15** 
  ```php
Route::get('/', 'index')->name('home.index');
  ```

### 4. **View the 3 Newest Products**

- **Controller:** `app/Http/Controllers/ProductController.php`

🔎 **Line 37** - Method `newest()`
  ```php
  public function newest(): View
  ```

- **Views:** `resources/views/home/index.blade.php`
 
🔎 **Line 36** 
  ```php
<a href="{{ route('product.newest') }}" class="btn btn-outline-dark">{{ __('home.explore') }}</a>
  ```
The entire view for this functionality is in `resources/views/product/newest.blade.php`


- **Routes:** `routes/web.php`

🔎 **Line 20** 
  ```php
  Route::get('/products/newest', 'newest')->name('product.newest');
  ```

### 5. **Generate Skincare Routine:**

Generates a detailed skincare routine based on the user's answers and recommended products, using the OpenAI API.

- **Interface:** `app/Contracts/RecommendationServiceInterface.php`  
  🔎 **Line 14** - Method `getRoutine()`
  ```php
  public function getRoutine(string $prompt): mixed;
  ```

- **Service:** `app/services/ChatGPTService.php`
  - 🔎 **Line 43** - Method `getRoutine()`
  ```php
  public function getRoutine(string $prompt): mixed
  {
      // Implementation of the method using OpenAI API
  }
  ```

- **Controller:** `app/Http/Controllers/SkincareTestController.php`
  - 🔎 **Line 57** - Method `generateRoutine()`
  ```php
  public function generateRoutine(SkincareTest $test): View
  {
      // Method that builds the prompt and calls the service to generate the routine
  }
  ```

- **Views:** `resources/views/skincare_test/recommendation.blade.php`
  - 🔎 **Line 33** 
  ```php
  <a href="{{ route('skincareTest.routine', ['test' => $viewData['test']->id]) }}" class="btn btn-primary"></a>
  ```

- **Routes:** `routes/web.php`
  - 🔎 **Line 72** 
  ```php
  Route::get('/skincare-test/{test}/routine', 'generateRoutine')->name('skincare_test.routine');
  ```