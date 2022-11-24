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
      "first_name": "John",
      "last_name": "Smith",
      "email": "john.smith@gmail.com",
      "is_admin": "True"
    }
    ```

### Get All Users

Returns the information about the All the users that is logged in.

* Require Authentication: true
* Request
  * Method: GET
  * URL: /api/users
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "users": [
      {
         "id": 1,
         "first_name": "John",
         "last_name": "Smith",
         "email": "john.smith@gmail.com",
         "is_admin": "True",
      },
     ]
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
      "first_name": "John",
      "last_name": "Smith",
      "is_admin": "True",
      "email": "john.smith@gmail.com",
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
      "first_name": "John",
      "last_name": "Smith",
      "email": "john.smith@gmail.com",
      "is_admin": "False",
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
      "first_name": "John",
      "last_name": "Smith",
      "is_admin": "True",
      "email": "john.smith@gmail.com",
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
         "Project": {
            "id": 1,
            "name": "Project name",
            "owner_id": 1,
         },
         "AllIssues": [
          {
            "id": 1,
            "summary": "first issue",
            "phase_id": 1,
            "owner_id": 1,
            "created_at": "2022-11-22 08:54:36",
            "updated_at": "2022-11-22 08:54:36",
            "user":     
             {
               "id": 1,
               "first_name": "John",
               "last_name": "Smith",
               "email": "john.smith@gmail.com",
               "is_admin": "True"
             }
          },
          {
            "id": 2,
            "summary": "Second issue",
            "phase_id": 1,
            "owner_id": 1,
            "created_at": "2022-11-22 08:54:36",
            "updated_at": "2022-11-22 08:54:36",
            "user":     
             {
               "id": 1,
               "first_name": "John",
               "last_name": "Smith",
               "email": "john.smith@gmail.com",
               "is_admin": "True"
             }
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
       "Phase":
         {
           "id": 1,
           "title": "First phase",      
           "project_id": 1,
           "owner_id": 1,
           "created_at": "2022-11-22 08:54:36",
           "updated_at": "2022-11-22 08:54:36",
           "Project": {
             "id": 1,
              "name": "Project name",
              "owner_id": 1,
           },
         },
       "User":
         {
           "id": 1,
           "first_name": "Yasha",      
           "lase_name": "Yang",
           "is_admin": "True",
         },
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
  * URL: /api/projects/issues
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
       "Phase":
         {
           "id": 1,
           "title": "First phase",      
           "project_id": 1,
           "owner_id": 1,
           "created_at": "2022-11-22 08:54:36",
           "updated_at": "2022-11-22 08:54:36",
           "Project": {
             "id": 1,
              "name": "Project name",
              "owner_id": 1,
           },
         },
       "User":
         {
           "id": 1,
           "first_name": "Yasha",      
           "lase_name": "Yang",
           "is_admin": "True",
         },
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

## PHASES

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
            "title": "first issue",
            "phase_id": 1,
            "owner_id": 1,
            "created_at": "2022-11-22 08:54:36",
            "updated_at": "2022-11-22 08:54:36",
          },
          {
            "id": 2,
            "title": "Second issue",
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
            "title": "Third issue",
            "phase_id": 2,
            "owner_id": 1,
            "created_at": "2022-11-22 08:54:36",
            "updated_at": "2022-11-22 08:54:36",
          },
          {
            "id": 4,
            "title": "Forth issue",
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

### Create a Phase for a Project based on the Phase's id

Create and return a new Phase for a project specified by id.

* Require Authentication: true
* Request
  * Method: POST
  * URL: /api/products/phases/:phaseId
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "title": "QA CHECK",
    }
    ```

* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 6,
      "project_id": 1,
      "owner_id": 1,
      "title": "QA CHECK",
      "created_at": "2022-11-22 08:54:36",
      "updated_at": "2022-11-22 08:54:36",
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
        "title": "Phase Title is required",
      }
    }
    ```

* Error response: Phase from the current user already exists for the Project
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Phase is already being used on this board!",
      "statusCode": 403
    }
    ```

### Edit a Phase

Update and return an existing Phase.

* Require Authentication: true
* Request
  * Method: PUT
  * URL: /api/products/phases/:phaseId
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "title": "PRODUCT CHECK"
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 6,
      "project_id": 1,
      "owner_id": 1,
      "title": "PRODUCT CHECK",
      "created_at": "2022-11-22 08:54:36",
      "updated_at": "2022-11-22 08:54:36",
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
        "title": "Title text is required"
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
      "message": "Phase couldn't be found",
      "statusCode": 404
    }
    ```

### Delete a Phase

Delete an existing Phase.

* Require Authentication: true
* Require proper authorization: Phase must belong to the current user
* Request
  * Method: DELETE
  * URL: /api/products/phases/:phaseId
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
      "message": "Phase couldn't be found",
      "statusCode": 404
    }
    ```
