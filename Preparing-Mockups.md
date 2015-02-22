# Preparing Mockups

After gathering customer requirements, you work with the Affable Bean staff to gain a clearer picture of how they expect the website to look and behave. You create a use-case that describes how the application will be used and encapsulates its behavior:
Use-Case

Customer visits the welcome page and selects a product category. Customer browses products within the selected category page, then adds a product to his or her shopping cart. Customer continues shopping and selects a different category. Customer adds several products from this category to shopping cart. Customer selects 'view cart' option and updates quantities for cart products in the cart page. Customer verifies shopping cart contents and proceeds to checkout. In the checkout page, customer views the cost of the order and other information, fills in personal data, then submits his or her details. The order is processed and customer is taken to a confirmation page. The confirmation page provides a unique reference number for tracking the customer order, as well as a summary of the order.


You also begin creating mockups. There are numerous ways to go about this task. For example, you could use storyboard software, or create a set of wireframes to relay the relationships between pages. Another common method is known as paper prototyping, where you collaborate with the customer by sketching ideas on paper.

In this scenario, we've produced mockups of the primary pages the user expects see when navigating through the website. When we later discuss the MVC design pattern, you'll note that these pages map to the views used by the application.

## Mockup of welcome page 	
welcome page
![](https://netbeans.org/images_www/articles/73/javaee/ecommerce/design/mockup-index-small.png)

The welcome page is the website's home page, and entry point for the application. It introduces the business and service to the user, and enables the user to navigate to any of the four product categories.

## Mockup of category page 	
category page
![](https://netbeans.org/images_www/articles/73/javaee/ecommerce/design/mockup-category-small.png)

The category page provides a listing of all products within the selected category. From this page, a user is able to view all product information, and add any of the listed products to his or her shopping cart. A user can also navigate to any of the provided categories.

## Mockup of cart page 	
cart page

The cart page lists all items held in the user's shopping cart. It displays product details for each item, and tallies the subtotal for the items in the cart. From this page, a user can:

    Clear all items in his or her cart
    (Clicking 'clear cart' causes the 'proceed to checkout' buttons and shopping cart table to disappear.)
    Update the quantity for any listed item
    (The price and quantity are updated; the subtotal is recalculated. If user sets quantity to '0', the product table row is removed.)
    Return to the previous category by clicking 'continue shopping'
    Proceed to checkout

## Mockup of checkout page 	
checkout page

The checkout page collects information from the customer using a form. This page also displays purchase conditions, and summarizes the order by providing calculations for the total cost.

The user is able to send personal details over a secure channel.

## Mockup of confirmation page 	
confirmation page

The confirmation page returns a message to the customer confirming that the order was successfully recorded. An order reference number is provided to the customer, as well as a summary listing order details.

Order summary and customer personal details are returned over a secure channel.

Also, you agree with staff on the following rules, which apply to multiple pages:

    The user is able to proceed to checkout from any page, provided that:
        The shopping cart is not empty
        The user is not already on the checkout page
        The user has not already checked out (i.e., is on the confirmation page)
    From all pages, the user is able to:
        View the status of his or her shopping cart (if it is not empty)
        Return to the welcome page by clicking the logo image
    The user is able to select the language (English or Czech) to view the page in for all pages except the confirmation page.
