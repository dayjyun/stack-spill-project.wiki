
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