## All endpoints that require authentication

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

## All endpoints that require proper authorization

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

## Log In a User

Logs in a current user with valid credentials and returns the current user's
information.

* Require Authentication: false
* Request
  * Method: POST
  * URL: '/api/session/'
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "email": "demo@user.io",
      "password": "hashed password"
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
      "firstName": "Demo",
      "lastName": "One",
      "email": "demo@user.com",
      "username": "demo",
      "profileImage": "Image URL"
      "token": "",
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
         "email": "Email is required",
         "password": "Password is required"
      }
    }
    ```

## Sign Up a User

Creates a new user, logs them in as the current user, and returns the current
user's information.

* Require Authentication: false
* Request
  * Method: POST
  * URL: '/api/users'
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "firstName": "Demo",
      "lastName": "One",
      "username": "demo",
      "email": "demo@user.io",
      "password": "hashed password",
      "profileImage": "Image URL",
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
      "firstName": "Demo",
      "lastName": "One",
      "username": "demo",
      "email": "demo@user.io",
      "profileImage": "Image URL",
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

## Get all Users

Returns all the users.

- Require Authentication: false
- Request

  - Method: GET
  - URL: /api/users
  - Body: none

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "Users": [
        {
          "id": 1,
          "firstName": "Demo",
          "lastName": "One",
          "username": "demo",
          "email": "demo@user.io",
          "profileImage": "Image URL"
        }
      ]
    }
    ```

## Get the Current User

Returns the information about the current user that is logged in.

* Require Authentication: true
* Request
  * Method: GET
  * URL: '/api/users/me'
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
     {
	   "id": 1,
	   "firsName": "Demo",
	   "lastName": "Lition",
	   "email": "demo@user.io",
	   "username": "demo",
	   "profileImage": "Image URL",
	  }
    ```

## Get a User by an ID

Returns the information about the current user that is logged in.

* Require Authentication: true
* Request
  * Method: GET
  * URL: '/api/users/:userId'
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
     {
	   "id": 1,
	   "firsName": "Demo",
	   "lastName": "Lition",
	   "email": "demo@user.io",
	   "username": "demo",
	   "profileImage": "Image URL",
	  }
    ```
-   Error response: Couldn't find a User with the specified id
    
    -   Status Code: 404
        
    -   Headers:
        
        -   Content-Type: application/json
    -   Body:
        ```json
        {
          "message": "User couldn't be found",
          "statusCode": 404
        }


## Edit User

Updates and returns existing user in session.

- Require Authentication: true
- Request

  - Method: PUT
  - URL: /api/users/me
  - Headers:
	  - Content-Type: application/json
  - Body: 

	```json
    {
       "firstName": "Demo",
       "lastName": "One",
       "username": "newdemo",
       "email": "demo@user.io",
       "profileImage": "Image URL"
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
        "username": "newdemo",
        "email": "demo@user.io",
        "profileImage": "Image URL"
        "createdAt": "2022-09-13 21:00:00",
        "updatedAt": "2022-09-13 21:00:00",
    }
    ```

## Get all Questions of a User from an ID
Returns a list of Questions created by a specific User
-   Require Authentication: false
    
-   Request
    
    -   Method: GET
    -   URL: /api/users/:userId/questions
    -   Body: none
-   Successful Response
    
    -   Status Code: 200
        
    -   Headers:
        
        -   Content-Type: application/json
    -   Body:
        ```json
        {
           Questions: [
			{
			   "id": 1,
			   "userId": 1,
			   "title": "Question Title",
			   "body": "Question body",
			   "createdAt": "2022-09-13 21:00:00",
			   "updatedAt": "2022-09-13 21:00:00",
			},
	        ],
        }
-   Error response: Couldn't find a User with the specified id
    
    -   Status Code: 404
        
    -   Headers:
        
        -   Content-Type: application/json
    -   Body:
        ```json
        {
          "message": "User couldn't be found",
          "statusCode": 404
        }

## Get all Answers of a User from an ID
Returns a list of Answers created by a specific User
-   Require Authentication: false
    
-   Request
    
    -   Method: GET
    -   URL: /api/users/:userId/answers
    -   Body: none
-   Successful Response
    
    -   Status Code: 200
        
    -   Headers:
        
        -   Content-Type: application/json
    -   Body:
        ```json
        {
           Answers: [
			{
			   "id": 1,
			   "userId": 1,
			   "body": "Answer body",
			   "createdAt": "2022-09-13 21:00:00",
			   "updatedAt": "2022-09-13 21:00:00",
			},
	        ],
        }
-   Error response: Couldn't find a User with the specified id
    
    -   Status Code: 404
        
    -   Headers:
        
        -   Content-Type: application/json
    -   Body:
        ```json
        {
          "message": "User couldn't be found",
          "statusCode": 404
        }


## Get all Questions

Returns all the questions.

- Require Authentication: false
- Request

  - Method: GET
  - URL: /api/questions
  - Body: none

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "Questions": [
        {
          "id": 1,
          "userId": 1,
          "title": "Question Title",
          "body": "Question body",
          "createdAt": "2022-09-13 21:00:00",
          "updatedAt": "2022-09-13 21:00:00",
        }
      ]
    }
    ```

## Get details of a Question from an ID

Returns the details of a song specified by its ID.

-   Require Authentication: false

-   Request

    -   Method: GET
    -   URL: /api/questions/:questionId
    -   Body: none
-   Successful Response

    -   Status Code: 200

    -   Headers:

        -   Content-Type: application/json
    -   Body:
        ```json
        {
          "Questions": [
            {
              "id": 1,
              "userId": 1,
              "title": "Question Title",
              "body": "Question body",
              "createdAt": "2022-09-13 21:00:00",
              "updatedAt": "2022-09-13 21:00:00",
            }
          ]
        }
-   Error response: Couldn't find a Question with the specified id
    
    -   Status Code: 404
        
    -   Headers:
        
        -   Content-Type: application/json
    -   Body:
        ```json
        {
          "message": "Question couldn't be found",
          "statusCode": 404
        }
## Create a Question
Creates and returns a new question.
-   Require Authentication: true
    
-   Request
    
    -   Method: POST
    -   URL: /api/questions
    -   Body: 
    
	```json
	{
	   "title":  "Question Title",
	   "body": "Question body",
	}
-   Successful Response
    
    -   Status Code: 200
        
    -   Headers:
        
        -   Content-Type: application/json
    -   Body:
        ```json
        {
          "Questions": [
            {
              "id": 1,
              "userId": 1,
              "title": "Question Title",
              "body": "Question body",
              "createdAt": "2022-09-13 21:00:00",
              "updatedAt": "2022-09-13 21:00:00",
            }
          ]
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
            "title": "Question title is required",
            "body": "Question body is required"
          }
        }
## Edit a Question
Updates and returns an existing question.
-   Require Authentication: true
-  Require proper authorization: Question must belong to the current user
    
-   Request
    
    -   Method: PUT
    -   URL: /api/questions/:questionId
    -   Body: 
    
		 ```json
		{
			"title":  "Question Title",
			"body": "Question body",
		}
-   Successful Response
    
    -   Status Code: 200
        
    -   Headers:
        
        -   Content-Type: application/json
    -   Body:
        ```json
        {
          "Questions": [
            {
              "id": 1,
              "userId": 1,
              "title": "Question Title",
              "body": "Question body",
              "createdAt": "2022-09-13 21:00:00",
              "updatedAt": "2022-09-13 21:00:00",
            }
          ]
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
            "title": "Question title is required",
            "body": "Question body is required"
          }
        }
        
-   Error response: Couldn't find a Question with the specified id
    
    -   Status Code: 404
        
    -   Headers:
        
        -   Content-Type: application/json
    -   Body:
        ```json
        {
          "message": "Question couldn't be found",
          "statusCode": 404
        }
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
-   Error response: Couldn't find a Question with the specified id
    
    -   Status Code: 404
        
    -   Headers:
        
        -   Content-Type: application/json
    -   Body:
        ```json
        {
          "message": "Question couldn't be found",
          "statusCode": 404
        }
## Create an Answer
Creates and returns a new answer.
-   Require Authentication: true
    
-   Request
    
    -   Method: POST
    -   URL: /api/questions/:questionId/answers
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
-   Error response: Couldn't find a Question with the specified id
    
    -   Status Code: 404
        
    -   Headers:
        
        -   Content-Type: application/json
    -   Body:
        ```json
        {
          "message": "Question couldn't be found",
          "statusCode": 404
        }

## Get details of an Answer from an ID
Returns the details of an answer specified by its id.
-   Require Authentication: false
    
-   Request
    
    -   Method: GET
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
-    Error response: Couldn't find an Answer with the specified ID
     -   Status Code: 404
	 -   Headers:
			- Content-Type: application/json
    	-   Body:
	    ```json
	    {
	      "message": "Question couldn't be found",
	      "statusCode": 404,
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
-    Error response: Couldn't find an Answer with the specified ID
     -   Status Code: 404
	 -   Headers:
			- Content-Type: application/json
    	-   Body:
	    ```json
	    {
	      "message": "Question couldn't be found",
	      "statusCode": 404,
	    }

## Delete an Answer

Deletes an existing answer.

-   Require Authentication: true

-  Require proper authorization: Answer must belong to the current user

-   Request
    
    -   Method: DELETE
    -   URL: /api/answers/:answerId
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
-   Error response: Couldn't find an Answer with the specified id
    
    -   Status Code: 404
        
    -   Headers:
        
        -   Content-Type: application/json
    -   Body:
        ```json
        {
          "message": "Answer couldn't be found",
          "statusCode": 404
        }

## Get all Upvotes in a Question based on the Question's ID
Returns the details of an upvote in a Question
-   Require Authentication: false
    
-   Request
    
    -   Method: GET
    -   URL: /api/questions/:questionId/upvotes
    -   Body: none
-   Successful Response
    
    -   Status Code: 200
        
    -   Headers:
        
        -   Content-Type: application/json
    -   Body:
        ```json
        {
           "id": 1,
           "userId": 1,
           "questionId": 1,
           "createdAt": "2022-09-13 21:00:00",
           "updatedAt": "2022-09-13 21:00:00",
        }
-   Error response: Couldn't find a Question with the specified id
    
    -   Status Code: 404
        
    -   Headers:
        
        -   Content-Type: application/json
    -   Body:
        ```json
        {
          "message": "Question couldn't be found",
          "statusCode": 404
        }

## Create an Upvote for a Question based on the Question's ID
Creates and returns a new upvote for a Question.
-   Require Authentication: true
    
-   Request
    
    -   Method: POST
    -   URL: /api/questions/:questionId/upvotes
    -   Body: 
    
	 ```json
	{
		"upvote": 1,
	}
-   Successful Response
    
    -   Status Code: 200
        
    -   Headers:
        
        -   Content-Type: application/json
    -   Body:
        ```json
        {
           "id": 1,
           "userId": 1,
           "questionId": 1,
           "createdAt": "2022-09-13 21:00:00",
           "updatedAt": "2022-09-13 21:00:00",
        }
-   Error response: Couldn't find a Question with the specified id
    
    -   Status Code: 404
        
    -   Headers:
        
        -   Content-Type: application/json
    -   Body:
        ```json
        {
          "message": "Question couldn't be found",
          "statusCode": 404
        }

## Delete an Upvote on a Question

Deletes an existing Upvote on a Question.

- Require Authentication: true
- Require proper authorization: Upvote must belong to the current user
- Request

  - Method: DELETE
  - URL: /api/questions/:questionId/upvotes
  - Body: none

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Successfully deleted",
      "statusCode": 200
    }
    ```

- Error response: Couldn't find a Question with the specified id

  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Question couldn't be found",
      "statusCode": 404
    }
    ```

## Get all Downvotes in a Question based on the Question's ID
Returns the details of a downvote in a Question
-   Require Authentication: false
    
-   Request
    
    -   Method: GET
    -   URL: /api/questions/:questionId/downvotes
    -   Body: none
-   Successful Response
    
    -   Status Code: 200
        
    -   Headers:
        
        -   Content-Type: application/json
    -   Body:
        ```json
        {
           "id": 1,
           "userId": 1,
           "questionId": 1,
           "createdAt": "2022-09-13 21:00:00",
           "updatedAt": "2022-09-13 21:00:00",
        }
-   Error response: Couldn't find a Question with the specified id
    
    -   Status Code: 404
        
    -   Headers:
        
        -   Content-Type: application/json
    -   Body:
        ```json
        {
          "message": "Question couldn't be found",
          "statusCode": 404
        }
        
## Create a Downvote for a Question based on the Question's ID
Creates and returns a new downvote for a Question.
-   Require Authentication: true
    
-   Request
    
    -   Method: POST
    -   URL: /api/questions/:questionsId/downvotes
    -   Body: 
    
	 ```json
	{
		"downvote": 1,
	}
-   Successful Response
    
    -   Status Code: 200
        
    -   Headers:
        
        -   Content-Type: application/json
    -   Body:
        ```json
        {
           "id": 1,
           "userId": 1,
           "questionId": 1,
           "createdAt": "2022-09-13 21:00:00",
           "updatedAt": "2022-09-13 21:00:00",
        }
-   Error response: Couldn't find a Question with the specified id
    
    -   Status Code: 404
        
    -   Headers:
        
        -   Content-Type: application/json
    -   Body:
        ```json
        {
          "message": "Question couldn't be found",
          "statusCode": 404
        }

## Delete a Downvote on a Question

Deletes an existing Downvote on a Question.

- Require Authentication: true
- Require proper authorization: Downvote must belong to the current user
- Request

  - Method: DELETE
  - URL: /api/questions/:questionId/downvotes
  - Body: none

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Successfully deleted",
      "statusCode": 200
    }
    ```

- Error response: Couldn't find a Question with the specified id

  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Question couldn't be found",
      "statusCode": 404
    }
    ```

## Get all Upvotes in an Answer based on the Answer's ID
Returns the details of an upvote in an Answer.
-   Require Authentication: false
    
-   Request
    
    -   Method: GET
    -   URL: /api/answers/:answerId/upvotes
    -   Body: none
-   Successful Response
    
    -   Status Code: 200
        
    -   Headers:
        
        -   Content-Type: application/json
    -   Body:
        ```json
        {
           "id": 1,
           "userId": 1,
           "answerId": 1,
           "createdAt": "2022-09-13 21:00:00",
           "updatedAt": "2022-09-13 21:00:00",
        }
-   Error response: Couldn't find an Answer with the specified id
    
    -   Status Code: 404
        
    -   Headers:
        
        -   Content-Type: application/json
    -   Body:
        ```json
        {
          "message": "Answer couldn't be found",
          "statusCode": 404
        }

## Create an Upvote for an Answer based on the Answer's ID
Creates and returns a new upvote for an Answer.
-   Require Authentication: true
    
-   Request
    
    -   Method: POST
    -   URL: /api/answers/:answerId/upvotes
    -   Body: 
    
	 ```json
	{
		"upvote": 1,
	}
-   Successful Response
    
    -   Status Code: 200
        
    -   Headers:
        
        -   Content-Type: application/json
    -   Body:
        ```json
        {
           "id": 1,
           "userId": 1,
           "answerId": 1,
           "createdAt": "2022-09-13 21:00:00",
           "updatedAt": "2022-09-13 21:00:00",
        }
-   Error response: Couldn't find an Answer with the specified id
    
    -   Status Code: 404
        
    -   Headers:
        
        -   Content-Type: application/json
    -   Body:
        ```json
        {
          "message": "Answer couldn't be found",
          "statusCode": 404
        }

## Delete an Upvote on an Answer

Deletes an existing Upvote on an Answer.

- Require Authentication: true
- Require proper authorization: Upvote must belong to the current user
- Request

  - Method: DELETE
  - URL: /api/answers/:answerId/upvotes
  - Body: none

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Successfully deleted",
      "statusCode": 200
    }
    ```

- Error response: Couldn't find an Answer with the specified id

  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Answer couldn't be found",
      "statusCode": 404
    }
    ```

## Get all Downvotes in an Answer based on the Answer's ID
Returns the details of a downvote in an Answer.
-   Require Authentication: false
    
-   Request
    
    -   Method: GET
    -   URL: /api/answers/:answerId/downvotes
    -   Body: none
-   Successful Response
    
    -   Status Code: 200
        
    -   Headers:
        
        -   Content-Type: application/json
    -   Body:
        ```json
        {
           "id": 1,
           "userId": 1,
           "answerId": 1,
           "createdAt": "2022-09-13 21:00:00",
           "updatedAt": "2022-09-13 21:00:00",
        }
-   Error response: Couldn't find an Answer with the specified id
    
    -   Status Code: 404
        
    -   Headers:
        
        -   Content-Type: application/json
    -   Body:
        ```json
        {
          "message": "Answer couldn't be found",
          "statusCode": 404
        }

## Create a Downvote for an Answer based on the Answer's ID
Creates and returns a new downvote for an Answer.
-   Require Authentication: true
    
-   Request
    
    -   Method: POST
    -   URL: /api/answers/:answerId/downvotes
    -   Body: 
    
	 ```json
	{
		"downvote": 1,
	}
-   Successful Response
    
    -   Status Code: 200
        
    -   Headers:
        
        -   Content-Type: application/json
    -   Body:
        ```json
        {
           "id": 1,
           "userId": 1,
           "answerId": 1,
           "createdAt": "2022-09-13 21:00:00",
           "updatedAt": "2022-09-13 21:00:00",
        }
-   Error response: Couldn't find an Answer with the specified id
    
    -   Status Code: 404
        
    -   Headers:
        
        -   Content-Type: application/json
    -   Body:
        ```json
        {
          "message": "Answer couldn't be found",
          "statusCode": 404
        }

## Delete a Downvote on an Answer

Deletes an existing Downvote on an Answer.

- Require Authentication: true
- Require proper authorization: Downvote must belong to the current user
- Request

  - Method: DELETE
  - URL: /api/answers/:answerId/downvotes
  - Body: none

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Successfully deleted",
      "statusCode": 200
    }
    ```

- Error response: Couldn't find an Answer with the specified id

  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Answer couldn't be found",
      "statusCode": 404
    }
    ```