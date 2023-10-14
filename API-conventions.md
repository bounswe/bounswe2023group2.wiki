# Purpose of document
This document aims to set the API standards of RaDP. Templates, standards or common best practice examples are not in the scope of this document.

# Status of document
Not even draft. Sketching the subject.

# Content
## General Structure

- The success or failure of an API call will be returned to the caller using response codes. 
- On error the response code will be set in an appropriate and consistent manner.
- Error messages will also be sent back as json. These should be as detailed as possible, even including some internet links (if necessary and possible)
- IMPORTANT: The teams should aim to use the error messages by the backend to show to the end user. 
- The multilingual character of the system should also be handled on backend.

## Response codes

- API functions should never exit with unhandled exceptions. All functions should handle erroneous situations and set the response code for failure.
- Examples:
   - On success: HTTP Status Code 200
   - On data not found: HTTP Status Code 404 (Not Found)
   - Unauthorized: HTTP Status Code 401
   - Any system error: HTTP Status Code 500

Team might check some resources about RestAPI best practices on the internet.

[One of these](https://stackoverflow.blog/2020/03/02/best-practices-for-rest-api-design/)

[Check HTTP status codes here.](https://restfulapi.net/http-status-codes/)

[Or this one.](https://www.torocloud.com/blog/http-status-codes-101-a-guide-implementing-status-codes-in-rest-apis)

## Error Messages

Will be defined in detail in JSON structure of our API standard, but as a base:

**ErrorMessage:** Will show detailed information about the error

**ErrorData:** Will show the erroneous data supplied by the call (eg. Resource 1012002 does not exist)

## Data
The json structure template shows.

## JSON structure - On successfull calls
Sample response codes to set standards:

### GET - Get single item - HTTP Response Code: 200
Single item response (Note the array structure of data, although it contains only one item):
```
    HTTP/1.1 200
    Content-Type: application/json

    {
        "status": "OK",
        "data": [
           "resources": [
               {
                  "resourceId": 1001,
                  "name": "shirt",
                  "color": "red",
                  "Sizes": [ "1", "2", "3"]
               }
            ]
        ]
    }
```

### GET - Get item list - HTTP Response Code: 200
```
    HTTP/1.1 200
    Pagination-Count: 100
    Pagination-Page: 5
    Pagination-Limit: 20
    Content-Type: application/json

    {
        "status": "OK",
        "data": [
           "resources": [
               {
                  "resourceId": 1001,
                  "name": "shirt",
                  "color": "red",
                  "Sizes": [ "1", "2", "3"]
               },
               {
                  "resourceId": 1002,
                  "name": "pants",
                  "color": "blue",
                  "Sizes": [ "1", "2", "3"]
               }
         ]
       ]
    }
```

### POST - Create a new item - HTTP Response Code: 201
```
    HTTP/1.1  201
    Location: /v1/items/12
    Content-Type: application/json
 
    {
      "status": "OK",
      "message": "The item was created successfully"
    }
```

### PUT - Update an item - HTTP Response Code: 200/204

If updated entity is to be sent after the update
```
    HTTP/1.1  200
    Content-Type: application/json
 
    {   "status": "OK",
        "data": [
           "resources": [
               {
                  "resourceId": 1001,
                  "name": "shirt",
                  "color": "red",
                  "Sizes": [ "1", "2", "3"]
               }
            ]
        ]
    }
```

If updated entity is not to be sent after the update
```
    HTTP/1.1  204
```

### DELETE - Delete an item - HTTP Response Code: 204
```
    HTTP/1.1  204
```

## JSON structure - On failure
Sample response codes to set standards:

### GET - HTTP Response Code: 404
```
    HTTP/1.1  404
    Content-Type: application/json
 
    {
      "status": "Error",
      "ErrorMessage": "The user does not exist",
      "ErrorData": "User: Cezmi Baskın"
    }
```

### DELETE - HTTP Response Code: 404
```
    HTTP/1.1  404
    Content-Type: application/json
 
    {
      "status": "Error",
      "ErrorMessage": "User not deleted",
      "ErrorData": [ 
                {
                    "message": "User: Cezmi Baskın does not exist"
                }
             ]
    }
```

### POST - HTTP Response Code: 400
```
    HTTP/1.1  404
    Content-Type: application/json
    {
      "status": "Error",
      "ErrorMessage": "User not updated",
      "ErrorData": [ {
                 "message": "Duplicate record for profile languages for User: Cezmi Baskın"
             }, 
             {
                 "message": "Invalid proficiency level for User: Cezmi Baskın"
             }
          ]
    }
```

### _ANY VERB_ - HTTP Response Code: 401 - Unauthorized access
```
    HTTP/1.1  401
    Content-Type: application/json
 
    {
      "status": "Error",
      "ErrorMessage": "User not authorized to do this",
      "ErrorData": [ {
                    "message": "User Cezmi Baskın can not create resources"
                 }
            ]
    }
```

### _ANY VERB_ HTTP Response Code: 401 - Login required
```
    HTTP/1.1  401
    Content-Type: application/json
 
    {
      "status": "Error",
      "ErrorMessage": "Login required",
      "ErrorData": [ 
                 {
                    "message": "Login to create resources"
                 }
            ]
    }
```

# Naming Conventions

For improved consistency, clarity, and predictability, adhering to a uniform naming convention for our API endpoints is critical. Below are the guidelines to be followed:

## URI Naming Guidelines

### 1. Use Lowercase Letters
- URIs should begin with a letter and utilize only lowercase letters.
  - **Correct:** `/users`, `/orders`
  - **Incorrect:** `/Users`, `/Orders`

### 2. Use Plural Nouns
- When pointing to collections of resources, always use plural nouns.
  - **Correct:** `/users`, `/orders`
  - **Incorrect:** `/user`, `/order`

### 3. Hyphen Separate Resource Names
- For improved readability in URI paths, separate literals/expressions using a hyphen (`-`).
  - **Correct:** `/user-info`, `/order-history`
  - **Incorrect:** `/userinfo`, `/orderhistory`

### 4. Underscore Separate Query Strings
- Separate literals/expressions in query strings using an underscore (`_`).
  - **Correct:** `/users?sort_by=name`, `/orders?filter_by_status=completed`
  - **Incorrect:** `/users?sort-by=name`, `/orders?filter-by-status=completed`

### 5. Use Sub-resource Collections for Relations
- For indicating a relationship to another collection of resources, sub-resource collections should be placed directly beneath an individual resource.
  - **Correct:** `/users/{user_id}/orders`, `/orders/{order_id}/items`
  - **Incorrect:** `/users/orders/{user_id}`, `/orders/items/{order_id}`

### 6. Use Top-Level Resources (When Possible)
- To ensure simplicity, aim for limited nesting of resources.
  - **Correct:** `/items/{item_id}`
  - **Incorrect:** `/users/{user_id}/items/{item_id}`

### 7. Avoid Verbs in the URI
- The HTTP verb should dictate the action, not the URI.

  | **Incorrect**       | **Correct**   |
  |---------------------|---------------|
  | GET /getAllUsers    | GET /users    |
  | POST /createUser    | POST /users   |
  | PUT /updateUser/1   | PUT /users/1  |
  | DELETE /deleteUser/1| DELETE /users/1|

---

It's essential to maintain these conventions across all teams and all parts of the project to ensure the API remains user-friendly, consistent, and easy to maintain.

