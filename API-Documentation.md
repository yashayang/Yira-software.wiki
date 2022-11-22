## USER AUTHENTICATION/AUTHORIZATION

### All endpoints that require authentication

All endpoints that require a current user to be logged in.

* Request: endpoints that require authentication
* Error Response: Require authentication
  * Status Code: 401
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Authentication required",
      "statusCode": 401
    }
    ```

### All endpoints that require proper authorization

All endpoints that require authentication and the current user does not have the
correct role(s) or permission(s).

* Request: endpoints that require proper authorization
* Error Response: Require proper authorization
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Forbidden",
      "statusCode": 403
    }
    ```

### Get the Current User

Returns the information about the current user that is logged in.

* Require Authentication: true
* Request
  * Method: GET
  * URL: /api/session
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "firstName": "John",
      "lastName": "Smith",
      "email": "john.smith@gmail.com",
      "username": "JohnSmith"
    }
    ```

### Log In a User

Logs in a current user with valid credentials and returns the current user's
information.

* Require Authentication: false
* Request
  * Method: POST
  * URL: /api/session
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "credential": "john.smith@gmail.com",
      "password": "secret password"
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "firstName": "John",
      "lastName": "Smith",
      "email": "john.smith@gmail.com",
      "username": "JohnSmith",
      "token": ""
    }
    ```

* Error Response: Invalid credentials
  * Status Code: 401
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Invalid credentials",
      "statusCode": 401
    }
    ```

* Error response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation error",
      "statusCode": 400,
      "errors": {
        "credential": "Email or username is required",
        "password": "Password is required"
      }
    }
    ```

### Sign Up a User

Creates a new user, logs them in as the current user, and returns the current
user's information.

* Require Authentication: false
* Request
  * Method: POST
  * URL: /api/users
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "firstName": "John",
      "lastName": "Smith",
      "email": "john.smith@gmail.com",
      "username": "JohnSmith",
      "password": "secret password"
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "firstName": "John",
      "lastName": "Smith",
      "email": "john.smith@gmail.com",
      "username": "JohnSmith",
      "token": ""
    }
    ```

* Error response: User already exists with the specified email
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "User already exists",
      "statusCode": 403,
      "errors": {
        "email": "User with that email already exists"
      }
    }
    ```

* Error response: User already exists with the specified username
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "User already exists",
      "statusCode": 403,
      "errors": {
        "username": "User with that username already exists"
      }
    }
    ```

* Error response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation error",
      "statusCode": 400,
      "errors": {
        "email": "Invalid email",
        "username": "Username is required",
        "firstName": "First Name is required",
        "lastName": "Last Name is required"
      }
    }
    ```

## ISSUES

### Get all Phases and Issues

Returns all the phases and issues for the project.

* Require Authentication: True
* Request
  * Method: GET
  * URL: /api/projects
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "AllPhases": [
       {
         "id": 1,
         "title": "TO DO",
         "project_id": 1,
         "owner_id": 1,
         "created_at": "2022-11-22 08:54:36",
         "updated_at": "2022-11-22 08:54:36",
         "Issues": [
          {
            "id": 1,
            "title": first issue,
            "phase_id": 1,
            "owner_id": 1,
            "created_at": "2022-11-22 08:54:36",
            "updated_at": "2022-11-22 08:54:36",
          },
          {
            "id": 2,
            "title": Second issue,
            "phase_id": 1,
            "owner_id": 1,
            "created_at": "2022-11-22 08:54:36",
            "updated_at": "2022-11-22 08:54:36",
          },
         ]
       },
       {
         "id": 2,
         "title": "IN PROGRESS",
         "project_id": 2,
         "owner_id": 1,
         "created_at": "2022-11-22 08:54:36",
         "updated_at": "2022-11-22 08:54:36",
         "AllIssues": [
          {
            "id": 3,
            "title": Third issue,
            "phase_id": 2,
            "owner_id": 1,
            "created_at": "2022-11-22 08:54:36",
            "updated_at": "2022-11-22 08:54:36",
          },
          {
            "id": 4,
            "title": Forth issue,
            "phase_id": 2,
            "owner_id": 1,
            "created_at": "2022-11-22 08:54:36",
            "updated_at": "2022-11-22 08:54:36",
          },
         ]
       },
      ]
    }
    ```

### Get details of a Issue

Returns the details of an issue specified by its id.

* Require Authentication: True
* Request
  * Method: GET
  * URL: /api/projects/issues/:issueId
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json

    {      
       "id": 1,
       "summary": "Forth issue",      
       "description": "first description",
       "attachment": "Desktop/Capstone_Project/file/image.jpg",
       "phase_id": 2,
       "owner_id": 1,
       "created_at": "2022-11-22 08:54:36",
       "updated_at": "2022-11-22 08:54:36",
       "AllComments": [
         {
           "id": 1,
           "comment": "First comment",      
           "issue_id": 1,
           "owner_id": 1,
           "created_at": "2022-11-22 08:54:36",
           "updated_at": "2022-11-22 08:54:36",
         },
       ],
       "AllPhases": [
         {
           "id": 1,
           "title": "First phase",      
           "project_id": 1,
           "owner_id": 1,
           "created_at": "2022-11-22 08:54:36",
           "updated_at": "2022-11-22 08:54:36",
         },
       ],
       "AllUsers": [
         {
           "id": 1,
           "first_name": "Yasha",      
           "lase_name": "Yang,
           "is_admin": "True",
         },
       ],
    }

    ```

* Error response: Couldn't find a Issue with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Product couldn't be found",
      "statusCode": 404
    }
    ```

### Create a New Issue

Creates and returns a new product.

* Require Authentication: true
* Request
  * Method: POST
  * URL: /api/projects/issues/:issueId
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
       "id": 1,
       "summary": "Forth issue",      
       "description": "first description",
       "attachment": "Desktop/Capstone_Project/file/image.jpg",
       "phase_id": 1,
       "owner_id": 1,
       "created_at": "2022-11-22 08:54:36",
       "updated_at": "2022-11-22 08:54:36",
       "AllUsers": [
         {
           "id": 1,
           "first_name": "Yasha",      
           "lase_name": "Yang,
           "is_admin": "True",
         },
       ],
    }
    ```

* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
       "id": 1,
       "summary": "Forth issue",      
       "description": "first description",
       "attachment": "Desktop/Capstone_Project/file/image.jpg",
       "phase_id": 1,
       "owner_id": 1,
       "created_at": "2022-11-22 08:54:36",
       "updated_at": "2022-11-22 08:54:36",
       "assignee": {
          "id": 1,
          "fist_name": "Second",
          "last_name": "User",
       },
       "reporter": {
          "id": 1,
          "fist_name": "Yasha",
          "last_name": "Yasha",
       },
    }
    ```

* Error Response: Body validation error
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation Error",
      "statusCode": 400,
      "errors": {
          "summary": "Summary is required",
          "reporter": "Reporter is required",
      }
    }
    ```

### Add an Attachment to a Issue based on the Issue's id

Create and return a new image for a product specified by id.

* Require Authentication: true
* AWS

    ```

### Edit an Issue

Updates and returns an existing issue.

* Require Authentication: true
* All the users can edit all the issues
* Request
  * Method: PUT
  * URL: /api/projects/issues/:issue_id
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {      
       "summary": "Forth issue",      
       "description": "first description",
       "attachment": "Desktop/Capstone_Project/file/image.jpg",
       "comment": "New comment", 
       "phase": "IN PROGRESS",
       "assignee": "Yasha Yang",
       "reporter": "Yasha Yang", 
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {      
       "id": 1,
       "summary": "Forth issue",      
       "description": "first description",
       "attachment": "Desktop/Capstone_Project/file/image.jpg",
       "phase_id": 2,
       "owner_id": 1,
       "created_at": "2022-11-22 08:54:36",
       "updated_at": "2022-11-22 08:54:36",
       "assignee": "Yasha Yang",
       "reporter": "Yasha Yang", 
       "Phase": [
         {
           "id": 2,
           "title": "IN PROGRESS",      
           "project_id": 1,
           "owner_id": 1,
           "created_at": "2022-11-22 08:54:36",
           "updated_at": "2022-11-22 08:54:36",
         },
       ],
    }
    ```

* Error Response: Body validation error
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation Error",
      "statusCode": 400,
      "errors": {
          "summary": "Summary is required",
          "reporter": "Reporter is required",
      }
    }
    ```

* Error response: Couldn't find a Issue with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Issue couldn't be found",
      "statusCode": 404
    }
    ```

### Delete an Issue

Deletes an existing issue.

* Require Authentication: true
* Require proper authorization: Product must belong to the current user
* Request
  * Method: DELETE
  * URL: /api/products/issues/:issue_id
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Successfully deleted",
      "statusCode": 200
    }
    ```

* Error response: Couldn't find a Issue with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Issue couldn't be found",
      "statusCode": 404
    }
    ```

## REVIEWS

### Get all Reviews of the Current User

Returns all the reviews written by the current user.

* Require Authentication: true
* Request
  * Method: GET
  * URL: /api/reviews/current
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "Reviews": [
        {
          "id": 1,
          "userId": 1,
          "productId": 1,
          "review": "This is an awesome Christmas Tree!",
          "stars": 5,
          "createdAt": "2021-11-19 20:39:36",
          "User": {
            "id": 1,
            "firstName": "John",
            "lastName": "Smith"
          },
          "Product": {
            "id": 1,
            "sellerId": 1,
            "category": "Christmas",
            "name": "Christmas Tree",
            "description": "This is a very pretty Christmas Tree",
            "price": 123.0,
            "stock": 50,
            "previewImage": "image url"
          },
          "ReviewImages": [
            {
              "id": 1,
              "url": "image url"
            }
          ]
        }
      ]
    }
    ```

### Get all Reviews by a Product's id

Returns all the reviews that belong to a product specified by id.

* Require Authentication: false
* Request
  * Method: GET
  * URL: /api/products/:product_id/reviews
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "Reviews": [
        {
          "id": 1,
          "userId": 1,
          "productId": 1,
          "review": "This is an awesome Christmas Tree!",
          "stars": 5,
          "User": {
            "id": 1,
            "firstName": "John",
            "lastName": "Smith"
          },
          "ReviewImages": [
            {
              "id": 1,
              "url": "image url"
            }
          ],
        }
      ]
    }
    ```

* Error response: Couldn't find a Product with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Product couldn't be found",
      "statusCode": 404
    }
    ```

### Create a Review for a Product based on the Product's id

Create and return a new review for a product specified by id.

* Require Authentication: true
* Request
  * Method: POST
  * URL: /api/products/:product_id/reviews
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "review": "This was an awesome Christmas Tree!",
      "stars": 5,
    }
    ```

* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "userId": 1,
      "productId": 1,
      "review": "This was an awesome Christmas Tree!",
      "stars": 5,
      "createdAt": "2021-11-19 20:39:36"
    }
    ```

* Error Response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation error",
      "statusCode": 400,
      "errors": {
        "review": "Review text is required",
        "stars": "Stars must be an integer from 1 to 5",
      }
    }
    ```

* Error response: Couldn't find a Product with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Product couldn't be found",
      "statusCode": 404
    }
    ```

* Error response: Review from the current user already exists for the Product
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "User already has a review for this product",
      "statusCode": 403
    }
    ```
---------???????-----------
---------???????-----------
---------???????-----------
---------???????-----------
### Add an Image to a Review based on the Review's id

Create and return a new image for a review specified by id.

* Require Authentication: true
* Require proper authorization: Review must belong to the current user
* Request
  * Method: POST
  * URL: /api/reviews/:review_id/images
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "url": "image url"
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "url": "image url"
    }
    ```

* Error response: Couldn't find a Review with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Review couldn't be found",
      "statusCode": 404
    }
    ```

* Error response: Cannot add any more images because there is a maximum of 10
  images per resource
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Maximum number of images for this resource was reached",
      "statusCode": 403
    }
    ```
---------???????-----------
---------???????-----------
---------???????-----------

### Edit a Review

Update and return an existing review.

* Require Authentication: true
* Require proper authorization: Review must belong to the current user
* Request
  * Method: PUT
  * URL: /api/reviews/:review_id
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "review": "This was an awesome Christmas Tree!",
      "stars": 5,
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "userId": 1,
      "productId": 1,
      "review": "This was an awesome Christmas Tree!",
      "stars": 5,
      "createdAt": "2021-11-19 20:39:36"
    }
    ```

* Error Response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation error",
      "statusCode": 400,
      "errors": {
        "review": "Review text is required",
        "stars": "Stars must be an integer from 1 to 5",
      }
    }
    ```

* Error response: Couldn't find a Review with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Review couldn't be found",
      "statusCode": 404
    }
    ```

### Delete a Review

Delete an existing review.

* Require Authentication: true
* Require proper authorization: Review must belong to the current user
* Request
  * Method: DELETE
  * URL: /api/reviews/:review_id
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Successfully deleted",
      "statusCode": 200
    }
    ```

* Error response: Couldn't find a Review with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Review couldn't be found",
      "statusCode": 404
    }
    ```

## CART ITEMS

### Get all the Current User's Cart Items

Return all the products that the current user has added to their cart.

* Require Authentication: true
* Request
  * Method: GET
  * URL: /api/cart_items/current
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "CartItems": [
        {
          "id": 1,
          "productId": 1,
          "Product": {
            "id": 1,
            "sellerId": 1,
            "category": "Christmas",
            "name": "Christmas Tree",
            "description": "This is a pretty Christmas Tree.",
            "price": 123.0,
            "stock": 50,
            "previewImage": "image url"
          },
          "userId": 2,
          "orderId": None,
          "quantity": 1
        }
      ]
    }
    ```
-----????-----
-----????-----
-----????-----
-----????-----
### Get all Cart Items of a Product based on the Product's id

Return all Carts a Product has been added to based on the Product's id. Showing how many people have added this item to their cart.

* Require Authentication: true
* Request
  * Method: GET
  * URL: /api/products/:product_id/cart_items
  * Body: none

* Successful Response: 
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "totalNumInCarts": 5,
      "CartItems": [
        {
          "productId": 1,
          "quantity": 1
        }
      ]
    }
    ```

* Error response: Couldn't find a Product with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Product couldn't be found",
      "statusCode": 404
    }
    ```
-----????-----
-----????-----
-----????-----
-----????-----


### Create a Cart Item from a Product based on the Product's id

Add a specific product to the logged in user's cart.

* Require Authentication: true
* Require proper authorization: Product must NOT be listed by the current user
* Request
  * Method: POST
  * URL: /api/products/:product_id/cart_items
  * Body:

    ```json
    {
      "quantity": 1
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "userId": 1,
      "productId": 2,
      "orderId": None,
      "quantity": 1
    }
    ```

* Error response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation error",
      "statusCode": 400,
      "errors": {
        "quantity": "Quantity must be greater than 0 and fewer than number of stock"
      }
    }
    ```

* Error response: Couldn't find a Product with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Product couldn't be found",
      "statusCode": 404
    }
    ```

* Error response: Current user cannot be the seller of the product to add it to their cart.
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "You can not add your own product to cart",
      "statusCode": 400
    }
    ```

### Edit a Cart Item

Update the quantity of a Cart Item.

* Require Authentication: true
* Require proper authorization: Cart Item must have been added by the current user
* Request
  * Method: PUT
  * URL: /api/cart_items/:cart_item_id
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "quantity": 2
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "userId": 1,
      "productId": 2,
      "orderId": None,
      "quantity": 2
    }
    ```

* Error response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation error",
      "statusCode": 400,
      "errors": {
        "quantity": "Quantity must be greater than 0 and fewer than number in stock"
      }
    }
    ```

* Error response: Couldn't find a Cart Item with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Cart Item couldn't be found",
      "statusCode": 404
    }
    ```

### Delete a Cart Item

Delete an existing cart item.

* Require Authentication: true
* Require proper authorization: Cart Item must have been added by the current user 
* Request
  * Method: DELETE
  * URL: /api/cart_items/:cart_item_id
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Successfully deleted",
      "statusCode": 200
    }
    ```

* Error response: Couldn't find a Cart Item with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Cart Item couldn't be found",
      "statusCode": 404
    }
    ```

* Error response: Couldn't find a Cart Item with the specified id
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "You are not the owner of this cart item",
      "statusCode": 400
    }
    ```

### Checkout all the Current User's Cart Items

Checkout all the products that the current user has added to their cart.

* Require Authentication: true
* Request
  * Method: DELETE
  * URL: /api/cart_items/checkout
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "these items have been purchased: 
        [{'product_id': 7, 'name': 'Christmas Tree', 'quantity': 3}]"
    }
    ```
* Error response: Product does not have enough stock
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "errors": "not enough stock for product: {product name}",
      "statusCode": 400
    }
    ```

## Add Query Filters to Get All Product Listings

Return products filtered by query parameters.

* Require Authentication: false
* Request
  * Method: GET
  * URL: /api/products
  * Query Parameters
    * keyword: string
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "Products":[
        {
          "id": 1,
          "sellerId": 1,
          "category": "Christmas",
          "name": "Christmas Tree",
          "description": "This is a very pretty Christmas Tree",
          "price": 123.0,
          "stock": 50,
          "avgRating": 4.5,
          "numReviews": 8,
          "storeName": "AnyaTuTu",
          "previewImage": "image url"
        }
      ]
    }
    ```
