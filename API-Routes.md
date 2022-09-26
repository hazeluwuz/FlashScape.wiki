## USER AUTHENTICATION/AUTHORIZATION

### All endpoints that require authentication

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

### All endpoints that require proper authorization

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

### Get the Current User

Returns the information about the current user that is logged in.

- Require Authentication: true
- Request

  - Method: GET
  - URL: /api/session
  - Body: none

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
      "email": "john.smith@gmail.com",
      "username": "JohnSmith"
    }
    ```

### Log In a User

Logs in a current user with valid credentials and returns the current user's
information.

- Require Authentication: false
- Request

  - Method: POST
  - URL: /api/session
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "credential": "john.smith@gmail.com",
      "password": "secret password"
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
      "email": "john.smith@gmail.com",
      "username": "JohnSmith",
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
        "credential": "Email or username is required",
        "password": "Password is required"
      }
    }
    ```

### Sign Up a User

Creates a new user, logs them in as the current user, and returns the current
user's information.

- Require Authentication: false
- Request

  - Method: POST
  - URL: /api/users
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "firstName": "John",
      "lastName": "Smith",
      "email": "john.smith@gmail.com",
      "username": "JohnSmith",
      "password": "secret password"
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
      "email": "john.smith@gmail.com",
      "username": "JohnSmith",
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
        "firstName": "First Name is required",
        "lastName": "Last Name is required",
        "email": "Invalid email",
        "username": "Username is required"
      }
    }
    ```

## CLASSES

### Get all Classes of the Current User

Returns all the Classes created by the current user.

- Require Authentication: true
- Request

  - Method: GET
  - URL: /api/classes/current
  - Body: none

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "classIds": [...]
    }
    ```

### Get all Classes

Returns all the classes.

- Require Authentication: false
- Request

  - Method: GET
  - URL: /api/classes
  - Body: none

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "Classes": [
        {
          "id": 1,
          "userId": 1,
          "name": "Demo Class",
          "description": "Demo Description",
          "deck_ids": [...]
        }
      ]
    }
    ```

### Get details of a Class by id

Returns the details of a class specified by its id.

- Require Authentication: false
- Request

  - Method: GET
  - URL: /api/classes/:classId
  - Body: none

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

  ```json
      {
        "id": 1,
        "userId": 1,
        "name": "Demo Class",
        "description": "Demo Description",
        "deck_ids": [...]
      }
  ```

- Error response: Couldn't find a Class with the specified id

  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Class couldn't be found",
      "statusCode": 404
    }
    ```

### Create a Class

Creates and returns a new class.

- Require Authentication: true
- Request

  - Method: POST
  - URL: /api/classes
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
        {
          "userId": 1,
          "name": "Demo Class",
          "description": "Demo Description"
        }
    ```

- Successful Response

  - Status Code: 201
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
      {
          "id": 1,
          "userId": 1,
          "name": "Demo Class",
          "description": "Demo Description"
      }
    ```

- Error Response: Body validation error

  - Status Code: 400
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Validation Error",
      "statusCode": 400,
      "errors": {
        "name": "Name is required",
        "description": "Description is required"
      }
    }
    ```

### Update a Class by id

Updates and returns an existing class.

- Require Authentication: true
- Require proper authorization: Class must belong to the current user
- Request

  - Method: PUT
  - URL: /api/classes/:classId
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
          "userId": 1,
          "name": "Demo Class",
          "description": "Demo Description",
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
          "userId": 1,
          "name": "Demo Class",
          "description": "Demo Description"
        }
    ```

- Error Response: Body validation error

  - Status Code: 400
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Validation Error",
      "statusCode": 400,
      "errors": {
        "name": "Name is required",
        "description": "Description is required"
      }
    }
    ```

- Error response: Couldn't find a Class with the specified id

  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Class couldn't be found",
      "statusCode": 404
    }
    ```

### Delete a Class by id

Deletes an existing class.

- Require Authentication: true
- Require proper authorization: Class must belong to the current user
- Request

  - Method: DELETE
  - URL: /api/classes/:classId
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

- Error response: Couldn't find a Class with the specified id

  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Class couldn't be found",
      "statusCode": 404
    }
    ```

## Decks

### Get all Decks of the Current User

Returns all the decks created by the current user.

- Require Authentication: true
- Request

  - Method: GET
  - URL: /api/decks/current
  - Body: none

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "deckIds": [...]
    }
    ```

### Get all Decks by a Class's id

Returns all the Decks that belong to a class specified by id.

- Require Authentication: false
- Request

  - Method: GET
  - URL: /api/classes/:classId/decks
  - Body: none

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "deckIds": [...]
    }
    ```

- Error response: Couldn't find a Class with the specified id

  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Class couldn't be found",
      "statusCode": 404
    }
    ```

### Create a Deck for a Class based on the Class's id

Create and return a new deck for a Class specified by id.

- Require Authentication: true
- Request

  - Method: POST
  - URL: /api/classes/:classId/decks
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "name": "Demo name"
    }
    ```

- Successful Response

  - Status Code: 201
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "id": 1,
      "userId": 1,
      "classId": 1,
      "name": "Demo name"
    }
    ```

- Error Response: Body validation errors

  - Status Code: 400
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Validation error",
      "statusCode": 400,
      "errors": {
        "name": "Name is required"
      }
    }
    ```

- Error response: Couldn't find a Class with the specified id

  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Class couldn't be found",
      "statusCode": 404
    }
    ```

### Edit a Deck

Update and return an existing deck.

- Require Authentication: true
- Require proper authorization: Deck must belong to the current user
- Request

  - Method: PUT
  - URL: /api/decks/:deckId
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "name": "Demo name"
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
      "userId": 1,
      "classId": 1,
      "name": "Demo name"
    }
    ```

- Error Response: Body validation errors

  - Status Code: 400
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Validation error",
      "statusCode": 400,
      "errors": {
        "name": "Name is required"
      }
    }
    ```

- Error response: Couldn't find a Deck with the specified id

  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Deck couldn't be found",
      "statusCode": 404
    }
    ```

### Delete a Deck

Delete an existing deck.

- Require Authentication: true
- Require proper authorization: Deck must belong to the current user
- Request

  - Method: DELETE
  - URL: /api/decks/:deckId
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

- Error response: Couldn't find a Deck with the specified id

  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Deck couldn't be found",
      "statusCode": 404
    }
    ```




## Cards

### Get all Cards of the Current User

Returns all the Cards created by the current user.

- Require Authentication: true
- Request

  - Method: GET
  - URL: /api/cards/current
  - Body: none

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "cardIds": [...]
    }
    ```

### Get all Cards by a Deck's id

Returns all the Cards that belong to a Deck specified by id.

- Require Authentication: false
- Request

  - Method: GET
  - URL: /api/decks/:deckId/cards
  - Body: none

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "cardIds": [...]
    }
    ```

- Error response: Couldn't find a Deck with the specified id

  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Deck couldn't be found",
      "statusCode": 404
    }
    ```

### Create a Card for a Deck based on the Deck's id

Create and return a new deck for a Deck specified by id.

- Require Authentication: true
- Request

  - Method: POST
  - URL: /api/decks/:deckId/cards
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "question": "Demo Question",
      "answer": "Demo Answer"
    }
    ```

- Successful Response

  - Status Code: 201
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "id": 1,
      "userId": 1,
      "deckId": 1,
      "question": "Demo Question",
      "answer": "Demo Answer",
      "mastery": 0
    }
    ```

- Error Response: Body validation errors

  - Status Code: 400
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Validation error",
      "statusCode": 400,
      "errors": {
        "question": "Question is required",
        "answer": "Answer is required"
      }
    }
    ```

- Error response: Couldn't find a Deck with the specified id

  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Deck couldn't be found",
      "statusCode": 404
    }
    ```

### Edit a Card

Update and return an existing card.

- Require Authentication: true
- Require proper authorization: Card must belong to the current user
- Request

  - Method: PUT
  - URL: /api/cards/:cardId
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "name": "Demo name",
      "mastery": 5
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
      "userId": 1,
      "deckId": 1,
      "question": "Demo Question",
      "answer": "Demo Answer",
      "mastery": 5
    }
    ```

- Error Response: Body validation errors

  - Status Code: 400
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Validation error",
      "statusCode": 400,
      "errors": {
        "question": "Question is required",
        "answer": "Answer is required",
      }
    }
    ```

- Error response: Couldn't find a Card with the specified id

  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Card couldn't be found",
      "statusCode": 404
    }
    ```

### Delete a Card

Delete an existing card.

- Require Authentication: true
- Require proper authorization: Card must belong to the current user
- Request

  - Method: DELETE
  - URL: /api/cards/:cardId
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

- Error response: Couldn't find a Card with the specified id

  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Card couldn't be found",
      "statusCode": 404
    }
    ```
