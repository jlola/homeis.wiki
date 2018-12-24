# Users

## Login user
**Request:**    
```POST http://<server>:<port>/api/users/login```    
```json
{
    "userName": "admin",
    "password": "admin",
    "sessionId": "sessionid"
}
```
**Response:**    
```json
{
    "sessionHash": "6a3fd2f6b2621c766a3f05ab026ab5ddbe4c370ef24def39fca1395b59e401f4"
}
```
**each request is sent with sessionHash ass password and username as user in basic authentication**    

## Log out user    

**Request:**    
```POST http://<server>:<port>/api/users/logout```    
```json
{
    "sessionHash": "6a3fd2f6b2621c766a3f05ab026ab5ddbe4c370ef24def39fca1395b59e401f4"
}
```       
## Change password

**Request:**    
```PUT http://<server>:<port>/api/users/changepassword```    
```json
{
    "id": "f14d17b9-c8db-4962-beb5-8cde403294e3",
    "oldPassword": "",
    "newPassword": "newpassword"
}
```
## Read users    
**Request:**    
```GET http://<server>:<port>/api/users```    

**Response:**    
```json
[
    {
        "id": "a7cbbe05-e95c-494a-940f-2d2d0bdc7f8f",
        "userName": "admin",
        "firstName": "",
        "lastName": ""
    },
    {
        "id": "eb097e91-663b-4d49-98e0-29b40b136500",
        "userName": "userName",
        "firstName": "firstName",
        "lastName": "lastName"
    }
]
```
## Get user
**Request**    
```GET http://<server>:<port>/api/users/<userId>```    
```GET http://<server>:<port>/api/users/4a9f705a-6f5f-4180-af62-f4befa790462```    

**Response:**    
```json
{
    "id": "4a9f705a-6f5f-4180-af62-f4befa790462",
    "userName": "userName",
    "firstName": "firstName",
    "lastName": "lastName"
}
```
## Find user by name
**Request:**    
```GET http://<server>:<port>/api/users/findbyname/<userName>```    
```GET http://<server>:<port>/api/users/findbyname/userName```    
**Response:**
```json
{
    "id": "01751af9-2515-496b-8931-0acaa02c39b7",
    "userName": "userName",
    "firstName": "adminFirstName",
    "lastName": "adminLastName"
}
```
## Create new user
**Request:**    
```POST http://<server>:<port>/api/users```    
```json
{
    "userName": "userName",
    "firstName": "firstName",
    "lastName": "lastName"
}
```
**Response:**    
```json
{
    "id": "a7ed4c0d-5ece-4f5a-b67e-c64618ee5f58",
    "userName": "userName",
    "firstName": "firstName",
    "lastName": "lastName"
}
```
## Update user
**Request:**    
```PUT http://<server>:<port>/api/users/<userId>```    
```PUT http://<server>:<port>/api/users/01751af9-2515-496b-8931-0acaa02c39b7```    
```json
{
    "id": "01751af9-2515-496b-8931-0acaa02c39b7",
    "userName": "admin",
    "firstName": "adminFirstName",
    "lastName": "adminLastName"
}
```
**Response:**    
```json
{
    "id": "01751af9-2515-496b-8931-0acaa02c39b7",
    "userName": "admin",
    "firstName": "adminFirstName",
    "lastName": "adminLastName"
}
```

## Delete user
```DELETE http://<server>:<port>/api/users/{userId}```    
```DELETE http://<server>:<port>/api/users/2983f07c-b84f-4faf-9312-d17f4798fb2e```    
**Response:**    
```json
{
    "message": "OK"
}
```
# Logs

## List of log files
**Request:**     
```GET https://192.168.88.209:82/api/logs```    

**Response:**    

```json
[
    "info20170531.txt",
    "info20170601.txt",
    "info20170602.txt",
    "info20170603.txt"
]
```

## Get log file

**Request:**     
```GET https://<server>:<port>/api/logs/info20170603.txt```    

**Response:**     
```json
{
    "info20170603.txt":"log text"
}
```

# Modbus

## Read list of connectors

**Request:**    
```GET http://<server>:<port>/api/connectors```    

**Response:**     
```JSON
[
    {
        "name": "modbus",
        "driver": "MODBUS",
        "port": "/dev/ttyUSB0"
    }
]
```

## Read registers

`Description: `
Reads from device {devaddress} base address:{base}, registers count: {count}

**Request**

```GET http://<server>:<port>/api/modbus/registers/<driver_name>/<device_address>/<start_position>/<count registers>```

```GET http://<server>:<port>/api/modbus/registers/modbus/2/0/10```

**Response:**
```json
[
    6,
    3,
    10,
    0,
    0,
    0,
    0,
    0,
    0,
    0
]
```

Error: Bad request 400

## Write to registers

**Request**

```PUT http://<server>:<port>/api/modbus/registers/<driver_name>/<device_address>/<register_position>/<value>```    
```PUT http://<server>:<port>/api/modbus/registers/modbus/3/3/1```    

Description: Write to device {devaddress} base address:{base}, new register value: {value}


## Add device to HomeIs

**Request**

```GET http://<server>:<port>/api/modbus/scan/<driver_name>/<device_address>```    

```GET http://<server>:<port>/api/modbus/scan/modbus/3```    

# Devices

## Read all devices

**Request:**
```GET https://<server>:<port>/api/onewiredevices```    

**Response:**
```json
[    
    {    
        "name": "m6 disabled",
        "id": "61ce5d2f-bee3-4781-b6b4-b5e3e2675fe5",
        "enabled": false,
        "address": "6",
        "connectionName": "modbus",
        "internal": false,
        "tags": [
            {
                "name": "-------",
                "id": "d44fe510-105f-46e4-97bd-deaf17e7406f",
                "nodeName": "value",
                "address": "6.9",
                "type": 4,
                "direction": 0,
                "value": "1",
                "error": true,
                "force": false,
                "value": "1",
                "unit": "",
                "addressName": "-------",
                "internal": false
            },    
            {
                "name": "-------",
                "id": "9db24347-36ad-4ead-a59c-3ac658429590",
                "nodeName": "value",
                "address": "6.7",
                "type": 4,
                "direction": 0,
                "value": "1",
                "error": true,
                "force": false,
                "value": "1",
                "unit": "",
                "addressname": "-------",
                "internal": false
            }   
        ]    
    }
]
```

# Folders

## Read all items from folders

**Request:**

```GET http://<server>:<port>/api/folder/allitems```    

**Response:**

```json
[
    {
        "name": "test",
        "nodeName": "folder",
        "id": "9033b8ed-4cb0-4d55-82dc-b5332aaafb71"
    },
    {
        "name": "test2",
        "nodeName": "folder",
        "id": "82a4336b-833f-4f56-b225-f5c4c7563dee"
    }
]
```

## Create folder

**Request:**

```POST http://<server>:<port>/api/folder```    

Params: 
```json
{
  "type": null, 
  "name": "subtest2", 
  "parentId": "9033b8ed-4cb0-4d55-82dc-b5332aaafb71"
}
```

**Response:**

ok

## Read folder

Request:

```GET http://<server>:<port>/api/folder/9033b8ed-4cb0-4d55-82dc-b5332aaafb71```    

**Response:**

```json
[
    {
        "name": "test",
        "nodeName": "folder",
        "id": "9033b8ed-4cb0-4d55-82dc-b5332aaafb71"
    }
]
```

## Read device data

**Request:**

```GET http://<server>:<port>/api/onewiredevices/b974e7b0-9ede-4f36-8b1a-ef3350```    

**Response:**

```json
[
    {
        "name": "internitag",
        "id": "b974e7b0-9ede-4f36-8b1a-ef335057fb50",
        "internal": true,
        "tags": [
            {
                "name": "tag1",
                "id": "887a4c58-da60-45a4-95e0-534da16f6b5c",
                "nodeName": "value",
                "address": "b974e7b0-9ede-4f36-8b1a-ef335057fb50.0",
                "type": 0,
                "direction": 2,
                "value": "0",
                "error": true,
                "force": false,
                "value": "0",
                "unit": " °C",
                "addressname": "",
                "internal": true
            }
        ]
    }
]
```

## Create internal device

**Request:**

```POST http://<server>:<port>/api/onewiredevices```    

params:

```json
{
  "name":"internal device",
  "tags":[],
  "internal":false
}
```

**Response:**
```json
[
    {
        "id": "b974e7b0-9ede-4f36-8b1a-ef335057fb50"
    }
]
```

## Create internal tag

**Request:**

```POST http://<server>:<port>/api/onewiredevices/devvalue```    

Params:

```json
{
  "parentId":"b974e7b0-9ede-4f36-8b1a-ef335057fb50",
  "name":"tag1",
  "type":0
}
```

**Response:**

OK

## Create email tag

**Request:**

```POST http://<server>:<port>/api/onewiredevices/devvalue```    

Params:

```json
{
  "parentId":"b974e7b0-9ede-4f36-8b1a-ef335057fb50",
  "name":"email tag",
  "type":5,
  "internal":true,
  "sender": "name@email.cz",
  "receivers":"name1@email.cz;name2@email.cz"
}
```

**Response:**

OK

# Expressions

## Get expression

```
GET http://<server>:<port>/api/expression/<expressionId>    
GET http://<server>:<port>/api/expression/5ec689fc-70b5-4fdd-b940-eac9256517e9    
```
Response:    
```json
{
    "name": "newExpression",
    "createTime": "2018-12-24T11:37:20.00Z",
    "modifyTime": "2018-12-24T11:37:20.00Z",
    "nodeName": "expression",
    "expression": "if(1== 1) then test=1 end",
    "errorMessage": "",
    "description": "",
    "id": "5ec689fc-70b5-4fdd-b940-eac9256517e9",
    "running": false,
    "parentId": "0e1d04bd-66ad-4025-a362-1731c22ca7c9",
    "tags": [
        {
            "name": "tagtest",
            "createTime": "2018-12-24T11:37:20.00Z",
            "modifyTime": "2018-12-24T11:37:20.00Z",
            "dirValueId": "846ed4f1-b567-4ad7-bc50-269231dbe2f5",
            "parentId": "5ec689fc-70b5-4fdd-b940-eac9256517e9",
            "id": "bef36261-e600-4f96-b985-4f7b4fb79e5d",
            "nodeName": "value",
            "address": "f8d86a27-0806-40e7-806f-93257042d449.0",
            "type": 0,
            "direction": 2,
            "value": "0",
            "valueChangeTime": "1970-01-01T01:00:00.00Z",
            "error": false,
            "force": false,
            "unit": "",
            "addressName": "",
            "virtual": true
        }
    ]
}

```

## Create expression

```POST http://<server>:<port>/api/expression```    
```json
{
  "parentId":"2144bf01-e768-4d0c-a57f-e615174f54a6",
  "id":"09cb0549-6df2-4998-8899-dfdafff303de",
  "expression":"\nif PA5==true then\n\tPA5 = false\n  \tPA3 = true\n else \n  PA5 = true\n  PA3 = false\n  end\nsleep(1)",
  "running":"1",
  "description":"",
  "name":"negace",
  "errormessage":"",
  "NodeName":"expression"
}
```

Response: 
200 OK

## Update expression
```PUT http://\<server\>:\<port\>/api/expression/<expressionid>```    
```PUT http://<server\>:\<port\>/api/expression/09cb0549-6df2-4998-8899-dfdafff303de```     
Response:    
200 OK    

## Add tag to expression    
```PUT http://<server>:<port>/api/expression/<expressionId>/addtag/<tagId>```    

```PUT http://<server>:<port>/api/expression/5ec689fc-70b5-4fdd-b940-eac9256517e9/addtag/bef36261-e600-4f96-b985-4f7b4fb79e5d```    

## Remove tag from expression    
```DELETE http://<server>:<port>/api/expression/<expressionId>/removetag/<tagId>```    

```DELETE http://<server>:<port>/api/expression/5ec689fc-70b5-4fdd-b940-eac9256517e9/removetag/bef36261-e600-4f96-b985-4f7b4fb79e5d    
```


##Test expression:

One time run of expression ( until call sleep or end of expression)

```GET http://<server>:<port>/api/expression/run/<id>```     

Response: 200OK

BadResponse: 403 
```json
{
  "Message": "Popis chyby + cislo radku"
}
```

All expression in directory

```GET /api/expression/folder/<folderId>```     
