# Purpose of document
This document aims to set the API standards of RaDP.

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

-