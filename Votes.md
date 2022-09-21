## Get all Votes in a Question based on the Question's ID
Returns the count of Votes in a Question
-   Require Authentication: false
    
-   Request
    
    -   Method: GET
    -   URL: /api/questions/:questionId/votes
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
           "vote": true,
           "questionId": 1,
           "answerId": null,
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

## Create an Vote for a Question based on the Question's ID
Creates and returns a new Vote for a Question.
-   Require Authentication: true
    
-   Request
    
    -   Method: POST
    -   URL: /api/questions/:questionId/votes
    -   Body: 
    
	 ```json
	{
		"vote": true/false,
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

## Delete a Vote on a Question

Deletes an existing Vote on a Question.

- Require Authentication: true
- Require proper authorization: Vote must belong to the current user
- Request

  - Method: DELETE
  - URL: /api/questions/:questionId/votes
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

## Get all Votes in an Answer based on the Answer's ID
Returns the count of Votes in an Answer.
-   Require Authentication: false
    
-   Request
    
    -   Method: GET
    -   URL: /api/answers/:answerId/votes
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
           "vote": true,
           "questionId": null,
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

## Create a Vote for an Answer based on the Answer's ID
Creates and returns a new Vote for an Answer.
-   Require Authentication: true
    
-   Request
    
    -   Method: POST
    -   URL: /api/answers/:answerId/votes
    -   Body: 
    
	 ```json
	{
		"vote": true/false,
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

## Delete a Vote on an Answer

Deletes an existing Vote on an Answer.

- Require Authentication: true
- Require proper authorization: Vote must belong to the current user
- Request

  - Method: DELETE
  - URL: /api/answers/:answerId/votes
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
