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

## PRODUCT LISTINGS

### Get all Products

Returns all the Products.

* Require Authentication: false
* Request
  * Method: GET
  * URL: /api/products
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "Products": [
        {
          "id": 1,
          "sellerId": 1,
          "category": "Christmas",
          "name": "Christmas Tree",
          "description": "This is a very pretty Christmas Tree",
          "price": 123.0,
          "stock": 50,
          "previewImage": "image url"
        }
      ]
    }
    ```

### Get all Products listed by the Current User

Returns all the products listed (created) by the current user.

* Require Authentication: true
* Request
  * Method: GET
  * URL: /api/products/current
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "Products": [
        {
          "id": 1,
          "sellerId": 1,
          "category": "Christmas",
          "name": "Christmas Tree",
          "description": "This is a very pretty Christmas Tree",
          "price": 123.0,
          "stock": 50,
          "avgRating": 4.5,
          "previewImage": "image url"
        }
      ]
    }
    ```

### Get details of a Product from an id

Returns the details of a product specified by its id.

* Require Authentication: false
* Request
  * Method: GET
  * URL: /api/products/:product_id
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json

    {
        "avgRating": 5.0,
        "category": "Halloween",
        "description": "A scary and fun sign for your coffee bar for Halloween!! It's about 12x23 inches in size. No other accessories included",
        "id": 1,
        "name": "Witches brew coffee house sign, coffee bar sign, Halloween sign, fall sign, coffee sign, witch sign, gift, PREORDER",
        "numReviews": 1,
        "price": "75.10",
        "productImages": [
            "https://i.etsystatic.com/16985177/r/il/6ca93a/3417627453/il_794xN.3417627453_omqu.jpg"
        ],
        "salesNumber": 639,
        "seller": "AnyaHoliday",
        "sellerId": 1,
        "stock": 5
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

### Create a Product Listing

Creates and returns a new product.

* Require Authentication: true
* Request
  * Method: POST
  * URL: /api/products
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "category": "Christmas",
      "name": "Christmas Tree",
      "description": "This is a very pretty Christmas Tree",
      "price": 123.0,
      "stock": 50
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
      "sellerId": 1,
      "category": "Christmas",
      "name": "Christmas Tree",
      "description": "This is a very pretty Christmas Tree",
      "price": 123.0,
      "stock": 50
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
          "category": "Category is required",
          "name": "Name is required",
          "description": "Description is required",
          "price": "Price is required (number more than 0)",
          "stock": "Stock is required (number more than 0)"
      }
    }
    ```

### Add an Image to a Product based on the Product's id

Create and return a new image for a product specified by id.

* Require Authentication: true
* Require proper authorization: Product must belong to the current user
* Request
  * Method: POST
  * URL: /api/products/:product_id/images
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
      "product_id": 1,
      "url": "image url"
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

* Error response: Current user is not the seller of this product
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "You are not the seller of this product",
      "statusCode": 403
    }
    ```

### Edit a Product Listing

Updates and returns an existing product.

* Require Authentication: true
* Require proper authorization: Product must belong to the current user
* Request
  * Method: PUT
  * URL: /api/products/:product_id
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "category": "Christmas",
      "name": "Christmas Tree",
      "description": "This is a very pretty Christmas Tree",
      "price": 123.0,
      "stock": 50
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
      "category": "Christmas",
      "name": "Christmas Tree",
      "description": "This is a very pretty Christmas Tree",
      "price": 123.0,
      "stock": 50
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
          "category": "Category is required",
          "name": "Name is required",
          "description": "Description is required",
          "price": "Price is required (number more than 0)",
          "stock": "Stock is required (number more than 0)"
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

* Error response: Current user is not the seller of this product
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "You are not the seller of this product",
      "statusCode": 403
    }
    ```
### Delete a Product Listing

Deletes an existing product.

* Require Authentication: true
* Require proper authorization: Product must belong to the current user
* Request
  * Method: DELETE
  * URL: /api/products/:product_id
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
