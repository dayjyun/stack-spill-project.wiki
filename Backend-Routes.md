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