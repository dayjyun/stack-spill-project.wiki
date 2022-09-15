## API Documentation

## All endpoints that require authentication

All endpoints that require a current user to be logged in.

- Request: endpoints that require authentication
- Error Response: Require authentication

  - Status Code: 401
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Authentication required",
      "statusCode": 401
    }
    ```

## All endpoints that require proper authorization

All endpoints that require authentication and the current user does not have the
correct role(s) or permission(s).

- Request: endpoints that require proper authorization
- Error Response: Require proper authorization

  - Status Code: 403
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Forbidden",
      "statusCode": 403
    }
    ```

## Get the Current User

Returns the information about the current user that is logged in.

- Require Authentication: true
- Request

  - Method: GET
  - URL: /api/users/me
  - Body: none

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "id": 1,
      "firstName": "Demo",
      "lastName": "One",
      "email": "demo@user.io",
      "username": "demo",
      "profileImage": "Image URL",
    }
    ```

## Log In a User

Logs in a current user with valid credentials and returns the current user's
information.

- Require Authentication: false
- Request

  - Method: POST
  - URL: /login
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "email": "demo@user.io",
      "password": "hashed password"
    }
    ```

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "id": 1,
      "firstName": "Demo",
      "lastName": "One",
      "email": "demo@user.io",
      "username": "demo",
      "profileImage": "Image URL",
      "token": ""
    }
    ```

- Error Response: Invalid credentials

  - Status Code: 401
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Invalid credentials",
      "statusCode": 401
    }
    ```

- Error response: Body validation errors

  - Status Code: 400
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Validation error",
      "statusCode": 400,
      "errors": {
        "email": "Email is required",
        "password": "Password is required"
      }
    }
    ```

## Sign Up a User

Creates a new user, logs them in as the current user, and returns the current
user's information.

- Require Authentication: false
- Request

  - Method: POST
  - URL: /signup
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "firstName": "John",
      "lastName": "Smith",
      "username": "JohnSmith",
      "email": "john.smith@gmail.com",
      "password": "secret password",
      "profileImage": "Image URL",
    }
    ```

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "id": 1,
      "firstName": "John",
      "lastName": "Smith",
      "username": "JohnSmith",
      "email": "john.smith@gmail.com",
      "profileImage" "Image URL"
      "token": ""
    }
    ```

- Error response: User already exists with the specified email

  - Status Code: 403
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "User already exists",
      "statusCode": 403,
      "errors": {
        "email": "User with that email already exists"
      }
    }
    ```

- Error response: User already exists with the specified username

  - Status Code: 403
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "User already exists",
      "statusCode": 403,
      "errors": {
        "username": "User with that username already exists"
      }
    }
    ```

- Error response: Body validation errors

  - Status Code: 400
  - Headers:
    - Content-Type: application/json
  - Body:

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

## Delete a Question

Deletes an existing question.

-   Require Authentication: true

-  Require proper authorization: Question must belong to the current user

-   Request
    
    -   Method: DELETE
    -   URL: /api/questions/:questionId
    -   Body: none
-   Successful Response
    
    -   Status Code: 200
        
    -   Headers:
        
        -   Content-Type: application/json
    -   Body:
        ```json
        {
          "message": "Successfully deleted",
          "statusCode": 200
        }
-   Error response: Couldn't find a question with the specified id
    
    -   Status Code: 404
        
    -   Headers:
        
        -   Content-Type: application/json
    -   Body:
        ```json
        {
          "message": "Question couldn't be found",
          "statusCode": 404
        }


## Get details of an Answer from an id

Returns the details of an answer specified by its id.

-   Require Authentication: false
    
-   Request
    
    -   Method: GET
    -   URL: /api/answers/
    -   Body: 
    
		 ```json
		{
			"body": "Answer body",
		}
-   Successful Response
    
    -   Status Code: 200
        
    -   Headers:
        
        -   Content-Type: application/json
    -   Body:
        ```json
        {
              "id": 1,
              "body": "Answer body",
              "questionId": 1,
              "userId": 1,
              "createdAt": "2022-09-13 21:00:00",
              "updatedAt": "2022-09-13 21:00:00",
        }
-   Error Response: Body validation error
    
    -   Status Code: 400
        
    -   Headers:
        
        -   Content-Type: application/json
    -   Body:
        ```json
        {
          "message": "Validation Error",
          "statusCode": 400,
          "errors": {
            "body": "Answer body is required"
          }
        }

## Edit an Answer

Updates and returns an exisiting answer.

-   Require Authentication: true

-   Require proper authorization: Answer must belong to the current user
    
-   Request
    
    -   Method: PUT
    -   URL: /api/answers/:answerId
    -   Body: 
	    ```json
	    {
		    "body": "Answer body",
		}
-   Successful Response
    
    -   Status Code: 200
        
    -   Headers:
        
        -   Content-Type: application/json
    -   Body:
        ```json
        {
              "id": 1,
              "body": "Answer body",
              "questionId": 1,
              "userId": 1,
              "createdAt": "2022-09-13 21:00:00",
              "updatedAt": "2022-09-13 21:00:00",
        }
-   Error Response: Body validation error
    
    -   Status Code: 400
        
    -   Headers:
        
        -   Content-Type: application/json
    -   Body:
        ```json
        {
          "message": "Validation Error",
          "statusCode": 400,
          "errors": {
            "body": "Answer body is required"
          }
        }
-    Error response: Couldn't find a Question with the specified ID
     -   Status Code: 404

	 -   Headers:
			- Content-Type: application/json
    	-   Body:
	 	```json
		 {
		     "message": "Question couldn't be found",
			 "statusCode": 404,
		 }