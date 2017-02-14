# Modbus

## Read registers

**Request**
`http://192.168.88.209:81/api/modbus/registers/<driver name>/<device address>/<strat position>/<count registers>`
http://192.168.88.209:81/api/modbus/registers/modbus/2/0/52

## Write to registers

`http://192.168.88.209:81/api/modbus/registers/<driver name>/<device address>/<register position>/<value>`
http://192.168.88.209:81/api/modbus/registers/modbus/3/3/1

## Add device to HomeIs

**Request**
`http://192.168.88.209:81/api/modbus/scan/<driver name>/<device address>`
http://192.168.88.209:81/api/modbus/scan/modbus/3

#Folders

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

================================================================================================

**Request:**
POST http://192.168.88.209:81/api/folder
data: {type: null, name: "subtest2", parentId: "9033b8ed-4cb0-4d55-82dc-b5332aaafb71"}

**Response:**
`ok`
================================================================================================

Request:
GET http://192.168.88.209:81/api/folder/9033b8ed-4cb0-4d55-82dc-b5332aaafb71

Response:

[
    {
        "name": "test",
        "NodeName": "folder",
        "id": "9033b8ed-4cb0-4d55-82dc-b5332aaafb71"
    }
]

================================================================================================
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

================================================================================================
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


================================================================================================
**Request:**
POST http://192.168.88.209:81/api/onewiredevices/devvalue/

Params:
{"parentid":"b974e7b0-9ede-4f36-8b1a-ef335057fb50","name":"tag1","type":0,"logged":true,"internal":true,"unit":" °C","force":false,"direction":0,"IsEnabled":true,"oldvalue":null,"setOutputState":0,"error":true,"__ko_mapping__":{"ignore":[],"include":["_destroy"],"copy":[],"observe":[],"mappedProperties":{},"copiedProperties":{}}}

**Response:**
OK
================================================================================================
**Request:**
GET http://192.168.88.209:81/api/connectors

**Response:**
`[`
    `{`
        `"Name": "modbus",`
        `"Driver": "MODBUS",`
        `"Port": "/dev/ttyUSB0"`
    `}`
`]`
================================================================================================
Descr: Cteni ze zarizeni {devaddress} bazova adresa:{base}, pocet registru: {count}
connector name bude v dropdownlistu, devaddres - zadas adresu - numberbox, base - number box- pocatecni adresa registru, pocet registru ktery chces cist


**Request:**
GET http://192.168.88.209:81/api/modbus/registers/{connectorname}/{devaddress}/{base}/{count}

Example:
GET http://192.168.88.209:81/api/modbus/registers/modbus/1/0/10
Precte 10 hodnot s pocatecni adresou 0 ze zarizeni s adresou 1 z connectoru modbus

**Response:**
Struktura odpovida excelu (1. registr je adresa modulu):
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



================================================================================================
Descr: Zapis do zarizeni {devaddress} bazova adresa:{base}, hodnota registru: {value}
connector name bude v dropdownlistu, devaddres - numberbox - zadas adresu, base - number box- pocatecni adresa registru, value - zapisovana hodnota


**Request:**
PUT http://192.168.88.209:81/api/modbus/registers/{connectorname}/{devaddress}/{base}/{value}

Example:
PUT http://192.168.88.209:81/api/modbus/registers/modbus/1/0/10
Zapise hodnotu 10 na adresu 0 zarizeni s adresou 1




=====================================================================
Expressions
=====================================================================

http://192.168.88.209:81/api/expression/{expressionid}/

PUT /api/expression/09cb0549-6df2-4998-8899-dfdafff303de

{"parentId":"2144bf01-e768-4d0c-a57f-e615174f54a6","id":"09cb0549-6df2-4998-8899-dfdafff303de","expression":"\nif PA5==true then\n\tPA5 = false\n  \tPA3 = true\n else \n  PA5 = true\n  PA3 = false\n  end\nsleep(1)","running":"1","description":"","name":"negace","errormessage":"","NodeName":"expression"}

POST http://192.168.88.209:81/api/expression/09cb0549-6df2-4998-8899-dfdafff303de/
PUT http://192.168.88.209:81/api/expression/09cb0549-6df2-4998-8899-dfdafff303de/

Resp: 200 OK

Test expression:
--------------------
Jednorazove spusteni vyrazu ( do konce fce nebo volani sleep)
GET api/expression/run/{id}
Response: 200OK
BadResponse: 403 
{
	Message: “Popis chyby + cislo radku”
}

Vsechny expresions v adresari
-------------------------------------------
GET /api/expression/folder/{folderId}

