# Logs

## List of log files
**Request:**
GET https://192.168.88.209:82/api/logs

**Response:**

```json
`[`
    `"info20170531.txt",`
    `"info20170601.txt",`
    `"info20170602.txt",`
    `"info20170603.txt"`
`]`

## Get log file

**Request:**
GET https://192.168.88.209:82/api/logs/info20170603.txt

**Response:**
{
    "info20170603.txt":"log text"
}

# Modbus

## Read list of connectors

**Request:**
GET http://192.168.88.209:81/api/connectors

**Response:**
[
    {
        "Name": "modbus",
        "Driver": "MODBUS",
        "Port": "/dev/ttyUSB0"
    }
]


## Read registers

`Description: `
Reads from device {devaddress} base address:{base}, registers count: {count}

**Request**

`GET http://192.168.88.209:81/api/modbus/registers/<driver_name>/<device_address>/<start_position>/<count registers>`

GET http://192.168.88.209:81/api/modbus/registers/modbus/2/0/10

**Response:**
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

Error: Bad request 400

## Write to registers

**Request**

`PUT http://192.168.88.209:81/api/modbus/registers/<driver_name>/<device_address>/<register_position>/<value>`

PUT http://192.168.88.209:81/api/modbus/registers/modbus/3/3/1

Description: Write to device {devaddress} base address:{base}, new register value: {value}


## Add device to HomeIs

**Request**

`GET http://192.168.88.209:81/api/modbus/scan/<driver_name>/<device_address>`

GET http://192.168.88.209:81/api/modbus/scan/modbus/3

# Devices

## Read all devices

**Request:**
GET https://192.168.88.209:82/api/onewiredevices

**Response:**
`[`    
    `{`    
        `"Name": "m6 disabled",`    
        `"Id": "61ce5d2f-bee3-4781-b6b4-b5e3e2675fe5",`    
        `"Enabled": false,`    
        `"Address": "6",`    
        `"ConnectionName": "modbus",`    
        `"Internal": false,`    
        `"Tags": [`    
            `{`    
                `"name": "-------",`    
                `"id": "d44fe510-105f-46e4-97bd-deaf17e7406f",`    
                `"NodeName": "value",`    
                `"address": "6.9",`    
                `"type": 4,`    
                `"direction": 0,`    
                `"value": "1",`    
                `"error": true,`    
                `"force": false,`    
                `"value": "1",`    
                `"unit": "",`    
                `"addressname": "-------",`    
                `"internal": false`    
            `},`    
            `{`    
                `"name": "-------",`    
                `"id": "9db24347-36ad-4ead-a59c-3ac658429590",`    
                `"NodeName": "value",`    
                `"address": "6.7",`    
                `"type": 4,`    
                `"direction": 0,`    
                `"value": "1",`    
                `"error": true,`    
                `"force": false,`    
                `"value": "1",`    
                `"unit": "",`    
                `"addressname": "-------",`    
                `"internal": false`    
            `}`    
        `]`    
    `}`    
`]`    

# Folders

## Read all items from folders

**Request:**

GET http://192.168.88.209:81/api/folder/allitems

**Response:**

[
    {
        "name": "test",
        "NodeName": "folder",
        "id": "9033b8ed-4cb0-4d55-82dc-b5332aaafb71"
    },
    {
        "name": "test2",
        "NodeName": "folder",
        "id": "82a4336b-833f-4f56-b225-f5c4c7563dee"
    }
]

## Create folder

**Request:**

POST http://192.168.88.209:81/api/folder

Params: {"type": null, "name": "subtest2", "parentId": "9033b8ed-4cb0-4d55-82dc-b5332aaafb71"}

**Response:**

ok

## Read folder

Request:

GET http://192.168.88.209:81/api/folder/9033b8ed-4cb0-4d55-82dc-b5332aaafb71

**Response:**

[
    {
        "name": "test",
        "NodeName": "folder",
        "id": "9033b8ed-4cb0-4d55-82dc-b5332aaafb71"
    }
]

## Read device data

**Request:**

GET http://192.168.88.209:81/api/onewiredevices/b974e7b0-9ede-4f36-8b1a-ef3350

**Response:**

[
    {
        "Name": "internitag",
        "Id": "b974e7b0-9ede-4f36-8b1a-ef335057fb50",
        "Internal": true,
        "Tags": [
            {
                "name": "tag1",
                "id": "887a4c58-da60-45a4-95e0-534da16f6b5c",
                "NodeName": "value",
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

## Create internal device

**Request:**

POST http://192.168.88.209:81/api/onewiredevices/

params:

{"Name":"internidevice","Tags":[],"Internal":false}

**Response:**
[
    {
        "id": "b974e7b0-9ede-4f36-8b1a-ef335057fb50"
    }
]

## Create internal tag

**Request:**

POST http://192.168.88.209:81/api/onewiredevices/devvalue/

Params:

{"parentid":"b974e7b0-9ede-4f36-8b1a-ef335057fb50","name":"tag1","type":0,"logged":true,"internal":true,"unit":" °C","force":false,"direction":0,"IsEnabled":true,"oldvalue":null,"setOutputState":0,"error":true,"__ko_mapping__":{"ignore":[],"include":["_destroy"],"copy":[],"observe":[],"mappedProperties":{},"copiedProperties":{}}}

**Response:**

OK

# Expressions

## Create expression

http://192.168.88.209:81/api/expression/{expressionid}/`

PUT /api/expression/09cb0549-6df2-4998-8899-dfdafff303de

{"parentId":"2144bf01-e768-4d0c-a57f-e615174f54a6","id":"09cb0549-6df2-4998-8899-dfdafff303de","expression":"\nif PA5==true then\n\tPA5 = false\n  \tPA3 = true\n else \n  PA5 = true\n  PA3 = false\n  end\nsleep(1)","running":"1","description":"","name":"negace","errormessage":"","NodeName":"expression"}

POST http://192.168.88.209:81/api/expression/09cb0549-6df2-4998-8899-dfdafff303de/

Response: 
200 OK

Test expression:

One time run of expression ( until call sleep or end of expression)

GET api/expression/run/{id}

Response: 200OK

BadResponse: 403 
{
	Message: “Popis chyby + cislo radku”
}

All expression in directory

GET /api/expression/folder/{folderId}
