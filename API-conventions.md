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
   - Unauthorized: HTTP Status Code 200
   - Any system error: HTTP Status Code 500

Team might check some resources about RestAPI best practices on the internet.

[One of these](https://stackoverflow.blog/2020/03/02/best-practices-for-rest-api-design/)

[Check HTTP status codes here.](https://restfulapi.net/http-status-codes/)

[Or this one.](https://www.torocloud.com/blog/http-status-codes-101-a-guide-implementing-status-codes-in-rest-apis)

## Error Messages

Will be defined in detail in JSON structure of our API standard, but as a base:
ErrorMessage: Will show detailed information about the error
ErrorData: Will show the erroneous data supplied by the call (eg. Resource 1012002 does not exist)

## Data
The json structure template shows.

## JSON structure
