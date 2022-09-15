## Get all Upvotes in a Question based on the Question's ID
Creates and returns a new upvote.
-   Require Authentication: false
    
-   Request
    
    -   Method: GET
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

## Get all Downvotes in a Question based on the Question's ID
Creates and returns a new upvote.
-   Require Authentication: false
    
-   Request
    
    -   Method: GET
    -   URL: /api/questions/:questionId/downvotes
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
        
## Create an Upvote for a Question based on the Question's ID
Creates and returns a new upvote.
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

## Create a Downvote for a Question based on the Question's ID
Creates and returns a new upvote.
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

## Get all Upvotes in an Answer based on the Answer's ID
Creates and returns a new upvote.
-   Require Authentication: false
    
-   Request
    
    -   Method: GET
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

## Get all Downvotes in an Answer based on the Answer's ID
Creates and returns a new upvote.
-   Require Authentication: false
    
-   Request
    
    -   Method: GET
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

## Create an Upvote for an Answer based on the Answer's ID
Creates and returns a new upvote.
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

## Create a Downvote for an Answer based on the Answer's ID
Creates and returns a new downvote.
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