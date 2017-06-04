# Logs

## List of log files
**Request:**
GET https://192.168.88.209:82/api/logs

**Response:**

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
[
    {
        "Name": "m6 disabled",
        "Id": "61ce5d2f-bee3-4781-b6b4-b5e3e2675fe5",
        "Enabled": false,
        "Address": "6",
        "ConnectionName": "modbus",
        "Internal": false,
        "Tags": [
            {
                "name": "-------",
                "id": "d44fe510-105f-46e4-97bd-deaf17e7406f",
                "NodeName": "value",
                "address": "6.9",
                "type": 4,
                "direction": 0,
                "value": "1",
                "error": true,
                "force": false,
                "value": "1",
                "unit": "",
                "addressname": "-------",
                "internal": false
            },
            {
                "name": "-------",
                "id": "9db24347-36ad-4ead-a59c-3ac658429590",
                "NodeName": "value",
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
            },
            {
                "name": "-------",
                "id": "519ff6d5-baef-4b43-850f-fb5ca31798a0",
                "NodeName": "value",
                "address": "6.5",
                "type": 4,
                "direction": 1,
                "value": "0",
                "error": true,
                "force": false,
                "value": "0",
                "unit": "",
                "addressname": "-------",
                "internal": false
            },
            {
                "name": "-------",
                "id": "b83c0fe6-e1eb-4dac-9d77-43a7957548fe",
                "NodeName": "value",
                "address": "6.3",
                "type": 4,
                "direction": 1,
                "value": "0",
                "error": true,
                "force": false,
                "value": "0",
                "unit": "",
                "addressname": "-------",
                "internal": false
            },
            {
                "name": "ScanOneWire",
                "id": "12d681de-4256-4c67-bc33-ee831a71a21a",
                "NodeName": "value",
                "address": "6.100",
                "type": 4,
                "direction": 1,
                "value": "1",
                "error": true,
                "force": false,
                "value": "1",
                "unit": "",
                "addressname": "ScanOneWire",
                "internal": false
            },
            {
                "name": "t2",
                "id": "083379af-bd42-4f12-8db6-2c19aed4fb32",
                "NodeName": "value",
                "address": "6.cd011564d288ff28",
                "type": 2,
                "direction": 0,
                "value": "18.56",
                "error": true,
                "force": false,
                "value": "18.56",
                "unit": "",
                "addressname": "-------",
                "internal": false
            },
            {
                "name": "t3",
                "id": "2f70f37b-fd28-41e7-8069-82c087b79807",
                "NodeName": "value",
                "address": "6.38011564dfb5ff28",
                "type": 2,
                "direction": 0,
                "value": "18.62",
                "error": true,
                "force": false,
                "value": "18.62",
                "unit": "",
                "addressname": "-------",
                "internal": false
            },
            {
                "name": "t4",
                "id": "31bdb455-071d-4cb6-bb46-407f1c8ffcd8",
                "NodeName": "value",
                "address": "6.4f011564ac33ff28",
                "type": 2,
                "direction": 0,
                "value": "18.25",
                "error": true,
                "force": false,
                "value": "18.25",
                "unit": "",
                "addressname": "-------",
                "internal": false
            },
            {
                "name": "t5",
                "id": "46632eca-19e7-4160-aebb-9c93bde70a4f",
                "NodeName": "value",
                "address": "6.b6011564af8bff28",
                "type": 2,
                "direction": 0,
                "value": "18.37",
                "error": true,
                "force": false,
                "value": "18.37",
                "unit": "",
                "addressname": "-------",
                "internal": false
            },
            {
                "name": "t1",
                "id": "05536e82-f70b-44bd-9437-002c726954a6",
                "NodeName": "value",
                "address": "6.bf800000262f6028",
                "type": 2,
                "direction": 0,
                "value": "18.43",
                "error": true,
                "force": false,
                "value": "18.43",
                "unit": "",
                "addressname": "t1",
                "internal": false
            }
        ]
    },
    {
        "Name": "m3",
        "Id": "9d0363c1-29ec-4a39-89a3-fdf4d2e6f3c2",
        "Enabled": true,
        "Address": "3",
        "ConnectionName": "modbus",
        "Internal": false,
        "Tags": [
            {
                "name": "I1",
                "id": "ece32896-70b1-402b-bfeb-c3d385128f9d",
                "NodeName": "value",
                "address": "3.9",
                "type": 4,
                "direction": 0,
                "value": "1",
                "error": false,
                "force": false,
                "value": "1",
                "unit": "",
                "addressname": "-------",
                "internal": false
            },
            {
                "name": "-------",
                "id": "ba242d1c-0c77-48e6-8793-c4695712e2df",
                "NodeName": "value",
                "address": "3.7",
                "type": 4,
                "direction": 0,
                "value": "1",
                "error": false,
                "force": false,
                "value": "1",
                "unit": "",
                "addressname": "-------",
                "internal": false
            },
            {
                "name": "o1",
                "id": "26a2ef78-ed9e-4d2f-aab7-d374d999ba0c",
                "NodeName": "value",
                "address": "3.5",
                "type": 4,
                "direction": 1,
                "value": "0",
                "error": false,
                "force": false,
                "value": "0",
                "unit": "",
                "addressname": "-------",
                "internal": false
            },
            {
                "name": "o2",
                "id": "3e0190c8-5fdc-4f18-a781-9e7292fa8e9b",
                "NodeName": "value",
                "address": "3.3",
                "type": 4,
                "direction": 1,
                "value": "0",
                "error": false,
                "force": false,
                "value": "0",
                "unit": "",
                "addressname": "-------",
                "internal": false
            },
            {
                "name": "ScanOneWire",
                "id": "41f72017-37df-4d2a-bfda-ade63f34aae5",
                "NodeName": "value",
                "address": "3.100",
                "type": 4,
                "direction": 1,
                "value": "0",
                "error": false,
                "force": false,
                "value": "0",
                "unit": "",
                "addressname": "ScanOneWire",
                "internal": false
            },
            {
                "name": "t1",
                "id": "11942767-9959-4d0e-9704-defaf0414322",
                "NodeName": "value",
                "address": "3.bf800000262f6028",
                "type": 2,
                "direction": 0,
                "value": "20.06",
                "error": false,
                "force": false,
                "value": "20.06",
                "unit": "",
                "addressname": "t1",
                "internal": false
            },
            {
                "name": "t2",
                "id": "e791c3a5-065e-4c0d-9af7-e71d69569746",
                "NodeName": "value",
                "address": "3.cd011564d288ff28",
                "type": 2,
                "direction": 0,
                "value": "19.75",
                "error": false,
                "force": false,
                "value": "19.75",
                "unit": "",
                "addressname": "t2",
                "internal": false
            },
            {
                "name": "t3",
                "id": "9b982418-dad3-4de1-a65e-8b13ea3f6f2a",
                "NodeName": "value",
                "address": "3.38011564dfb5ff28",
                "type": 2,
                "direction": 0,
                "value": "19.87",
                "error": false,
                "force": false,
                "value": "19.87",
                "unit": "",
                "addressname": "t3",
                "internal": false
            },
            {
                "name": "t4",
                "id": "d32b7409-75d5-4529-99e6-8acb547b82cb",
                "NodeName": "value",
                "address": "3.4f011564ac33ff28",
                "type": 2,
                "direction": 0,
                "value": "19.87",
                "error": false,
                "force": false,
                "value": "19.87",
                "unit": "",
                "addressname": "t4",
                "internal": false
            },
            {
                "name": "t5",
                "id": "6b09364d-08c7-400f-952a-79894d45004c",
                "NodeName": "value",
                "address": "3.b6011564af8bff28",
                "type": 2,
                "direction": 0,
                "value": "19.81",
                "error": false,
                "force": false,
                "value": "19.81",
                "unit": "",
                "addressname": "t5",
                "internal": false
            }
        ]
    },
    {
        "Name": "wcvetrak",
        "Id": "8785e1d9-533c-40d9-8406-bbe2c207ef82",
        "Enabled": true,
        "Address": "4",
        "ConnectionName": "modbus",
        "Internal": false,
        "Tags": [
            {
                "name": "i1",
                "id": "e8d9d5fd-4fde-408f-80b7-294f80fe62f2",
                "NodeName": "value",
                "address": "4.1",
                "type": 4,
                "direction": 0,
                "value": "1",
                "error": false,
                "force": false,
                "value": "1",
                "unit": "",
                "addressname": "i1",
                "internal": false
            },
            {
                "name": "tlacitko vetrak koupelna",
                "id": "9f74ff31-3f8b-429f-b5ad-2b7c9b1c6e9e",
                "NodeName": "value",
                "address": "4.2",
                "type": 4,
                "direction": 0,
                "value": "1",
                "error": false,
                "force": false,
                "value": "1",
                "unit": "",
                "addressname": "vypinac",
                "internal": false
            },
            {
                "name": "i3",
                "id": "fcd3219e-a3da-42ff-a6bf-d15bcea970f7",
                "NodeName": "value",
                "address": "4.3",
                "type": 4,
                "direction": 0,
                "value": "1",
                "error": false,
                "force": false,
                "value": "1",
                "unit": "",
                "addressname": "i3",
                "internal": false
            },
            {
                "name": "vetrak koupelna",
                "id": "34addebf-091a-4c29-b548-ffd019c01e49",
                "NodeName": "value",
                "address": "4.4",
                "type": 4,
                "direction": 1,
                "value": "0",
                "error": false,
                "force": false,
                "value": "0",
                "unit": "",
                "addressname": "vetrak_koupelna_o1",
                "internal": false
            },
            {
                "name": "ScanOneWire",
                "id": "91803381-b0dd-4577-84d7-9dd5fb8ba733",
                "NodeName": "value",
                "address": "4.100",
                "type": 4,
                "direction": 1,
                "value": "0",
                "error": false,
                "force": false,
                "value": "0",
                "unit": "",
                "addressname": "ScanOneWire",
                "internal": false
            },
            {
                "name": "teplota",
                "id": "ead11ce9-8e69-40c8-ae25-dec162e09d15",
                "NodeName": "value",
                "address": "4.cc0000060a9ff628",
                "type": 2,
                "direction": 0,
                "value": "25.56",
                "error": false,
                "force": false,
                "value": "25.56",
                "unit": "°C",
                "addressname": "teplota",
                "internal": false
            }
        ]
    },
    {
        "Name": "interni",
        "Id": "b4ec3847-d78f-4828-a114-9953c1f29132",
        "Enabled": true,
        "Internal": true,
        "Tags": [
            {
                "name": "timer_vetrak_koupelna",
                "id": "ac2878a6-1a31-45f5-a08f-e9c87fc0fb1d",
                "NodeName": "value",
                "address": "b4ec3847-d78f-4828-a114-9953c1f29132.0",
                "type": 1,
                "direction": 2,
                "value": "10",
                "error": true,
                "force": false,
                "value": "10",
                "unit": "",
                "addressname": "timer_vetrak_koupelna",
                "internal": true
            }
        ]
    }
]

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
