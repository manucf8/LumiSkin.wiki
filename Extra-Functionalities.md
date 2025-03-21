# Description
These are the additional functionalities our app will have:

1. **Generate PDF Sales Invoice**: The platform will allow users to download a PDF invoice for each purchase they make. The invoice will include details such as the customer's name, purchased products, unit prices, total amount paid, and transaction date, providing a clear and organized receipt for reference or tracking purposes.  

2. **Search Products by Category**: Users can search for products by general categories like makeup or skincare, or explore specific subcategories such as blush, eyeshadow, or facial soap. This flexible search system improves the user experience allowing a quick and personalized navigation based on their preferences.  

3. **View Top 3 Best-Selling Products**: A dynamic ranking will display the top three best-selling products on the platform. This list will automatically update based on completed sales, helping to highlight the most popular items and allowing users to easily identify the most trending products.  

4. **View the 3 Newest Products**: The page will showcase the three newest products using the "created_at" attribute to sort and display recent additions to the plataform. This feature helps users quickly discover the latest items, keeping them updated about new arrivals in makeup and skincare.


# Implementation
1. 
2.
3.
4. This functionality is available at `http://127.0.0.1:8000/products/newest`. The code that was written to achieve this functionality is found in:
- ProductController.php : the method is called public function newest()
- Views: The graphical interface is designed inside `product/newest.blade.php`