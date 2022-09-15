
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
           Answer: [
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
