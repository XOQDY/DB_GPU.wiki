# Overview
This is an API specification for usage in a GPU warehouse that allows users to access information about GPUs and where they are located, as well as adjust warehouse stock quantities.
# Common Components
## Request Headers
### Accept
```Accept: application/json```

The media type/types acceptable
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
## API
### Get all graphic card data
* Request ```GET /api/all-gpu/```
* Header ```Accept: application/json```
* Respone status code 200 with a list of JSON object
* Respone body
```json
[    
  {
    "id": 1, 
    "name": "AMD FirePro 2270 (ATI FireGL)",
    "asic": "",
    "vendor": "0x1002",
    "device": "0x68F2",
    "apu": 0,
    "mobile_part": 0
  }, 
  {
    "id": 2, 
    "name": "AMD FirePro 2270",
    "asic": "",
    "vendor": "0x1002",
    "device": "0x68F2",
    "apu": 0,
    "mobile_part": 0
  }, 
  ...
]
```
## Get name all graphic card data
* Request ```GET /api/all-gpu/name/```
* Header ```Accept: application/json```
* Respone status code 200 with a list of JSON object
* Respone body
```json
[    
  {
    "name": "AMD FirePro 2270 (ATI FireGL)"
  }, 
  {
    "name": "AMD FirePro 2270",
  },
  {
    "name": "AMD FirePro 2460",
  }, 
  ...
]
```
## Get name, vendor and device all graphic card data
* Request ```GET /api/all-gpu/name-vendor-device/```
* Header ```Accept: application/json```
* Respone status code 200 with a list of JSON object
* Respone body
```json
[    
  {
    "name": "AMD FirePro 2270 (ATI FireGL)",
    "vendor": "0x1002",
    "device": "0x68F2",
  }, 
  {
    "name": "AMD FirePro 2270",
    "vendor": "0x1002",
    "device": "0x68F2",
  }, 
  ...
]
```
### Get graphic card data by id
* Request ```GET /api/gpu-id/{id}/```
* Parameter ```id: The id of graphic card data you want```
* Header ```Accept: application/json```
* Respone status code 200 with a JSON object
* Respone body
```json   
{
  "id": 156, 
  "name": "AMD Radeon HD 7400 Series",
  "asic": "NI",
  "vendor": "0x1002",
  "device": "0x677B",
  "apu": 0,
  "mobile_part": 0
}
```
### Get name and mobile part of graphic card by mobile part
* Request ```GET /api/gpu-mobile-part/{mobile_part}```
* Header ```Accept: application/json```
* Respone status code 200 with a list of JSON object
* Respone body
```json
[    
  {
    "name": "AMD Mobility Radeon HD 5000 Series",
    "mobile_part": 1
  }, 
  {
    "name": "AMD Mobility Radeon HD 5000 Series",
    "mobile_part": 1
  }, 
  {
    "name": "AMD Mobility Radeon HD 5000 Series",
    "mobile_part": 1
  }, 
  {
    "name": "AMD Mobility Radeon HD 5000",
    "mobile_part": 1
  }, 
  ...
]
```
### Get all warehouse data
* Request ```GET /api/all-warehouse/```
* Header ```Accept: application/json```
* Respone status code 200 with a list of JSON object
* Respone body
```json
[    
  {
    "id": 1, 
    "price": 32640,
    "quantity": 54,
    "zone": "I"
  }, 
  {
    "id": 2, 
    "price": 29669,
    "quantity": 53,
    "zone": "G"
  },
  {
    "id": 3, 
    "price": 7630,
    "quantity": 5,
    "zone": "C"
  },  
  ...
]
```
### Get warehouse data by zone
* Request ```GET /api/warehouse-zone/{zone}```
* Paremeter ```zone: The zone of the stock in warehouse that you want```
* Header ```Accept: application/json```
* Respone status code 200 with a list of JSON object
* Respone body
```json
[    
  {
    "id": 45, 
    "price": 4501,
    "quantity": 31,
    "zone": "A"
  }, 
  {
    "id": 51, 
    "price": 32892,
    "quantity": 50,
    "zone": "A"
  },
  {
    "id": 74, 
    "price": 27943,
    "quantity": 93,
    "zone": "A"
  },  
  ...
]
```
### Get warehouse data by smaller than specific price
* Request ```GET /api/warehouse-smaller-price/{price}```
* Paremeter ```price: price that you want to receive warehouse data for a specified price that is lower```
* Header ```Accept: application/json```
* Respone status code 200 with a list of JSON object
* Respone body
```json
[    
  {
    "id": 3, 
    "price": 7630,
    "quantity": 5,
    "zone": "C"
  }, 
  {
    "id": 6, 
    "price": 8986,
    "quantity": 73,
    "zone": "L"
  },
  {
    "id": 11, 
    "price": 9162,
    "quantity": 44,
    "zone": "W"
  },  
  ...
]
```
### Get warehouse data that have quantity in stock
* Request ```GET /api/warehouse-have/```
* Header ```Accept: application/json```
* Respone status code 200 with a list of JSON object
* Respone body
```json
[    
  {
    "id": 1, 
    "price": 32640,
    "quantity": 54,
    "zone": "I"
  }, 
  {
    "id": 2, 
    "price": 29669,
    "quantity": 53,
    "zone": "G"
  },
  {
    "id": 3, 
    "price": 7630,
    "quantity": 5,
    "zone": "C"
  },  
  ...
]
```
### Update stock in warehouse

* Request ```PUT /api/warehouse/```
* Header ```Accept: application/json```
* Request body  

KEY|VALUE
---|---
id|id of gpu that you want to update
quantity|quantity that you want to add in id
* Respone status code 200 and an updated json object
* Respone body
```json
{
  "id": 387, 
  "price": 17308,
  "quantity": 40,
  "zone": "M"
}
```
### Get all graphic card data and warehouse data
* Request ```GET /api/all-warehouse-gpu/```
* Header ```Accept: application/json```
* Respone status code 200 with a list of JSON object
* Respone body
```json
[    
  {
    "id": 1, 
    "name": "AMD FirePro 2270 (ATI FireGL)",
    "asic": "",
    "vendor": "0x1002",
    "device": "0x68F2",
    "apu": 0,
    "mobile_part": 0,
    "price": 32640,
    "quantity": 54,
    "zone": "I"
  }, 
  {
    "id": 2, 
    "name": "AMD FirePro 2270",
    "asic": "",
    "vendor": "0x1002",
    "device": "0x68F2",
    "apu": 0,
    "mobile_part": 0
    "price": 29669,
    "quantity": 53,
    "zone": "G"
  }, 
  ...
]
```
### Get name and zone of graphic card data in warehouse data
* Request ```GET /api/warehouse-gpu-name-zone/```
* Header ```Accept: application/json```
* Respone status code 200 with a list of JSON object
* Respone body
```json
[    
  {
    "name": "AMD FirePro 2270 (ATI FireGL)",
    "zone": "I"
  }, 
  {
    "name": "AMD FirePro 2270",
    "zone": "G"
  }, 
  {
    "name": "AMD FirePro 2460",
    "zone": "C"
  }, 
  ...
]
```