# Description
These are the additional functionalities our app will have:

1. **Download Order as PDF**: After completing a purchase, users will have the option to download a PDF summary of their order. This document includes essential details such as the customer name, order date, delivery date, list of purchased products, quantities, prices, and the total amount. The feature uses a pre-designed Blade view and the DomPDF package to generate a well-formatted file. This functionality allows users to easily keep a digital or printed record of their skincare or makeup purchases for future reference.

2. **Search Products by Category**: Users can search for products by general categories like makeup or skincare, or explore specific subcategories such as blush, eyeshadow, or facial soap. This flexible search system improves the user experience allowing a quick and personalized navigation based on their preferences.  

3. **View Top 4 Best-Selling Products**: A dynamic ranking will display the top four best-selling products on the platform. This list will automatically update based on completed sales, helping to highlight the most popular items and allowing users to easily identify the most trending products.  

4. **View the 3 Newest Products**: The page will showcase the three newest products using the "created_at" attribute to sort and display recent additions to the plataform. This feature helps users quickly discover the latest items, keeping them updated about new arrivals in makeup and skincare.

5. **Generate Skincare Routine**: The platform will generate a personalized skincare routine based on the user’s responses to a skincare test and the recommended products. This feature uses artificial intelligence to analyze user preferences, skin type, and product recommendations to create a detailed step-by-step skincare routine including cleansing, moisturizing, sun protection, and other essential steps. Users will receive tailored guidance to improve their skincare regimen effectively.


# Implementation
1. 
2.
3.
### 5. **Generate Skincare Routine:**

Generates a detailed skincare routine based on the user's answers and recommended products, using the OpenAI API.

- **Interface:** `app/Contracts/RecommendationServiceInterface.php`  
  🔎 **Line 9** - Method `getRoutine()`
  ```php
  public function getRoutine(string $prompt): mixed;
  ```

- **Service:** `app/services/ChatGPTService.php`
  - 🔎 **Line 46** - Method `getRoutine()`
  ```php
  public function getRoutine(string $prompt): mixed
  {
      // Implementation of the method using OpenAI API
  }
  ```

- **Controller:** `app/Http/Controllers/SkincareTestController.php`
  - 🔎 **Line 52** - Method `generateRoutine()`
  ```php
  public function generateRoutine(SkincareTest $test): View
  {
      // Method that builds the prompt and calls the service to generate the routine
  }
  ```

- **Views:** `resources/views/skincare_test/recommendation.blade.php`
  - 🔎 **Line 24** 
  ```php
  <a href="{{ route('skincare_test.routine', ['test' => $viewData['test']->id]) }}" class="btn btn-primary">
     Generate Skincare Routine
  </a>
  ```

- **Routes:** `routes/web.php`
  - 🔎 **Line 62** 
  ```php
  Route::get('/skincare-test/{test}/routine', 'generateRoutine')->name('skincare_test.routine');
  ```