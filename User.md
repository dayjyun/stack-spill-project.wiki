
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
