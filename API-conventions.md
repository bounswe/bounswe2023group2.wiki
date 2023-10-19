## 1. Introduction

### 1.1 Purpose of Document
This document aims to set the API standards of DaRP. Coding templates, coding standards, or common best practice code examples are not in the scope of this document.

### 1.2 Status of Document
Ongoing.

## 2. General Structure & Handling

### 2.1 Response Handling
- Response codes will indicate the success or failure of an API call.
- On error, the response code and detailed JSON error messages will be returned.
- Teams should use backend error messages to inform the end user.
- The multilingual nature of the system is managed on the backend.

### 2.2 Response Codes
- API functions should gracefully handle errors and provide appropriate response codes.
   - **Success:** HTTP 200
   - **Data Not Found:** HTTP 404
   - **Unauthorized:** HTTP 401
   - **System Error:** HTTP 500

*External Resources:* 
- [RestAPI Best Practices](https://stackoverflow.blog/2020/03/02/best-practices-for-rest-api-design/)
- [HTTP Status Codes](https://restfulapi.net/http-status-codes/)
- [HTTP Status Codes 101](https://www.torocloud.com/blog/http-status-codes-101-a-guide-implementing-status-codes-in-rest-apis)

### 2.3 Error Messages
Error messages will adhere to our API's JSON structure standard. Base components include:
- **ErrorMessage:** Detailed error information.
- **ErrorData:** Specifics on the problematic data supplied by the call (e.g., "Resource 1012002 does not exist").


## 3. JSON structure 

### 3.1 On successfull calls
Sample response codes to set standards:

#### 3.1.1 GET - Single item (HTTP 200)
Single item response (Note the array structure of data, although it contains only one item):
```
    HTTP/1.1 200
    Content-Type: application/json

    {
      "status": "OK",
      "data": {
        "resources": [
          {
            "resourceId": 1001,
            "name": "shirt",
            "color": "red",
            "Sizes": [
              "1",
              "2",
              "3"
            ]
          }
        ]
      }
    }
```

#### 3.1.2 GET - Item List (HTTP 200)
```
    HTTP/1.1 200
    Pagination-Count: 100
    Pagination-Page: 5
    Pagination-Limit: 20
    Content-Type: application/json

    {
      "status": "OK",
      "data": {
        "resources": [
          {
            "resourceId": 1001,
            "name": "shirt",
            "color": "red",
            "Sizes": [
              "1",
              "2",
              "3"
            ]
          },
          {
            "resourceId": 1002,
            "name": "shirt",
            "color": "black",
            "Sizes": [
              "1",
              "2",
              "3"
            ]
          }
        ]
      }
    }
```

#### 3.1.3 POST - Create New Item (HTTP 201)
```
    HTTP/1.1  201
    Location: /v1/items/12
    Content-Type: application/json
 
    {
      "status": "OK",
      "message": "Resource created",
      "data": [
                 {
                    "resourceId": 1001
                 }
               ]
    }
```

#### 3.1.4 PUT - Update Item (HTTP 200/204)

##### 3.1.4.1 If updated entity is to be sent after the update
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

##### 3.1.4.2 If updated entity is not to be sent after the update
```
    HTTP/1.1  204
```

#### 3.1.5 DELETE - Item (HTTP 204)
```
    HTTP/1.1  204
```

### 3.2 On failure
Sample response codes to set standards:

#### 3.2.1 GET (HTTP 404)
```
    HTTP/1.1  404
    Content-Type: application/json
 
    {
      "status": "Error",
      "ErrorMessage": "The user does not exist",
      "ErrorData": 
      "ErrorData": [ 
              {
                  "message": "User: Cezmi Baskın does not exist"
              }
      ]
    }
```

#### 3.2.2 DELETE (HTTP 404)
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

#### 3.2.3 POST (HTTP 400)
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

#### 3.2.4 _ANY VERB_ (HTTP 401: Unauthorized access)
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

#### 3.2.5 _ANY VERB_ (HTTP 401: Login required)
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

# 4. Naming Conventions

For improved consistency, clarity, and predictability, adhering to a uniform naming convention for our API endpoints is critical. Below are the guidelines to be followed:

## 4.1 URI Naming Guidelines

### 4.1.1 Use Lowercase Letters
- URIs should begin with a letter and utilize only lowercase letters.
  - **Correct:** `/users`, `/orders`
  - **Incorrect:** `/Users`, `/Orders`

### 4.1.2 Use Plural Nouns
- When pointing to collections of resources, always use plural nouns.
  - **Correct:** `/users`, `/orders`
  - **Incorrect:** `/user`, `/order`

### 4.1.3 Hyphen Separate Resource Names
- For improved readability in URI paths, separate literals/expressions using a hyphen (`-`).
  - **Correct:** `/user-info`, `/order-history`
  - **Incorrect:** `/userinfo`, `/orderhistory`

### 4.1.4 Underscore Separate Query Strings
- Separate literals/expressions in query strings using an underscore (`_`).
  - **Correct:** `/users?sort_by=name`, `/orders?filter_by_status=completed`
  - **Incorrect:** `/users?sort-by=name`, `/orders?filter-by-status=completed`

### 4.1.5 Use Sub-resource Collections for Relations
- For indicating a relationship to another collection of resources, sub-resource collections should be placed directly beneath an individual resource.
  - **Correct:** `/users/{user_id}/orders`, `/orders/{order_id}/items`
  - **Incorrect:** `/users/orders/{user_id}`, `/orders/items/{order_id}`

### 4.1.6 Use Top-Level Resources (When Possible)
- To ensure simplicity, aim for limited nesting of resources.
  - **Correct:** `/items/{item_id}`
  - **Incorrect:** `/users/{user_id}/items/{item_id}`

### 4.1.7 Avoid Verbs in the URI
- The HTTP verb should dictate the action, not the URI.

  | **Incorrect**       | **Correct**   |
  |---------------------|---------------|
  | GET /getAllUsers    | GET /users    |
  | POST /createUser    | POST /users   |
  | PUT /updateUser/{id}| PUT /users/{id}|
  | DELETE /deleteUser/{id}| DELETE /users/{id}|

---

It's essential to maintain these conventions across all teams and all parts of the project to ensure the API remains user-friendly, consistent, and easy to maintain.

