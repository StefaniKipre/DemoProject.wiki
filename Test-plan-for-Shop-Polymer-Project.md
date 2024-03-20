
•	Project name: Shop Polymer Project

•	Module: 

•	Test plan owner: Stefani Kiprevska

•	Date: 12.03.2024
***

Description of functionality
 
This test plan outlines the automated tests designed to verify the core functionalities of the website including interactions with shadow DOM elements. These components rely on shadow root to encapsulate their styles and behavior, potentially impacting how users interact with them.
***

Scope
 
•	Verify product details (name, price, image) are displayed correctly within shadow DOM elements.

•	Test adding product to shopping cart utilizing shadow DOM elements.

•	Verify user interface elements like quantity selection or size options work as expected within shadow DOM boundaries.

•	Check if cart items and details are presented accurately, considering shadow DOM usage.

•	Check functionalities when updating cart quantities and adding or removing items to ensure interaction with shadow DOM elements.

•	Verify the checkout flow and functionalities within the shadow DOM elements.

| **Test Case Id** | **Title** | **Description** | **Expected result** | **Pass/Fail criteria** |
| ---------------- | --------- | --------------- | ------------------- | ---------------------- |
| TC-01  | Verify images on Product Pages and Listings  | Select different menu categories (e.g., “Ladies T-shirts”, “Men’s Outerwear”) and navigate through product listings. | All product pages and listings accessed during the test should display their corresponding images correctly. | The user can successfully navigate to the Polymer Shop Project homepage and products pages/listings. |
| TC-02  | Verify size and quantity selection in product and cart  | This test case verifies that users can select size and quantity for a product and modify the quantity within the cart, considering shadow DOM usage. | Size options and quantity selection are available for the chosen product, user adds them to cart and is able to modify quantity within the cart. | Chosen product with selected size and quantity is successfully added to the cart, quantity modification is allowed and cart updates accordingly. |
| TC-03  | Verify adding and removing multiple items to cart  | 1.User adds one or more items to shopping cart with desired size and quantity. 2.User removes one of the multiple added products from cart. | 1.The shopping cart displays all the added products with their corresponding quantities. 2.The cart reflects the removal of the items by updating the displayed products and the cart total. | User can add multiple products to the cart with specified quantities. The cart accurately reflects the added products and their quantities. The user can successfully remove any item from cart while the cart updates accordingly. |
| TC-04  | Verify checkout flow and functionalities (Shadow DOM) | 1.A user adds items to the cart, proceeds to checkout, enters valid information for all required fields and completes a successful purchase. 2.Test how the checkout process handles invalid input for different fields. | 1.The checkout process completes successfully, and a confirmation message is displayed. 2.Checkout process should not submit with invalid input and appropriate error messages are displayed guiding the user towards correction. | 1.User successfully navigates through the checkout flow and the checkout process completes without errors. 2.User attempts checkout with invalid information, the checkout process does not submit and a corresponding error message is displayed next to the relevant field. |

***

Tools and resources 

•	Cypress testing framework

•	Google Chrome

•	Shop Polymer Project (https://shop.polymer-project.org/checkout)

***

Schedule

•	Test case development: 5 days

•	Test execution: 2 days

•	Defect reporting and retesting: 2 days

***

Approval

This test requires approval from:

•	Marija Trifuna


