## Get all Questions of a User from an ID
Returns the details of an upvote in a Question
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
