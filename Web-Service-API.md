# Overview
This is an API specification for usage in a GPU warehouse that allows users to access information about GPUs and where they are located, as well as adjust warehouse stock quantities.
# Common Components
## Request Headers
### Authorization
```Authorization: Bearer <token>```

HTTP basic authentication credentials
### Content-Length
```Content-Length: 348```

The length of the request body in bytes
### Content-Type
```Content-Type: application/x-www-form-urlencoded```

The content type of the body of the request (used in POST and PUT requests).
### User-Agent
```User-Agent: HTTPTool/1.0```

The string that identifies the user agent
## HTTP Status Codes
Code|Message|Description
---|---|---
200|OK|This is the standard “OK” status code for a successful HTTP request
201|Created|This is the status code that confirms that the request was successful and, as a result, a new resource was created
204|Fulfilled|This status code confirms that the server has fulfilled the request but does not need to return information
400|Bad Request|The server cannot understand and process a request due to a client error
401|Unauthorized|This status code request occurs when authentication is required but has failed or not been provided
403|Forbidden|The server refuses to accept it. This happens if a client/user requires the necessary permission or they may need an account to access the resource
404|Not Found|The request is valid, but the resource cannot be found on the server
409|Conflict|A request conflicts with the current state of the resource
500|Internal Server Error/Not Closed|The server cannot fulfill a request due to an unexpected issue