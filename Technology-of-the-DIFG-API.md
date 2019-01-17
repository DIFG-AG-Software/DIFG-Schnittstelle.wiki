# Technology of the DIFG API
The DIFG API is a message-based communication protocol. Every message has the same structure, only the payload differs. This makes it possible to communicate with only one endpoint within the local network or even the internet. Every contributor has to provide an https endpoint for receiving messages.

## Authorization
Every contributor is provided with a unique DIFG-API-ID that identifies him within the system. A list of all recognized and authorized DIFG-API-Id’s is available at (SERVER??), so every receiver of a message is able to check who is sending a message (e.g. for selling special interfaces). To get your API-ID, please get in touch with DIFG.
In addition, the sender has to provide a Bearer API-KEY which is provided by the receiver of the message. This is mandatory to secure the endpoint.

## Message structure
A message has to be send using Http POST and the JSON format. It consists of the HTTP header and the request body. The sender will receive a response from the receiver of the message.

### Request header
The sender has to provide the following request header:

Header | Content
---|---
Content-Type | application/json
Authorization | Bearer API-KEY

### Request body

The request body encapsulates the message in JSON format. It is defined as follows:

**Message**

| | Type | Description | Required
 ---|---|---|---
id | string | Unique ID oft he message. Format: GUID or UUID | Yes
sender | Sender | Identification data of the sender | Yes
receiver | Receiver| Extended identification data of the receiver (Could by used for location routing e.g.). | No
messageType | string | Type of the message. See messagetypes for further information. | Yes
payload | object | Payload oft he message, according to the messageType. | Yes

**Sender**

||Type|Description|Required
---|---|---|---
|id|string|DIFG-API-ID of the sender|yes
name|string|Name of the sender|yes

**Receiver**

||Type|Description|Required
---|---|---|---
clientId|string|Additional data to identify the receiver. Could be used e.g. for a client with several locations and routing of a message through the internet.|yes

**Example of a message**

```
{
    "id" : "088eee45-0935-4e61-a91d-c1f0d6561120",
    "sender": {
        "id": "PARTNER_1",
        "name": "Examplepartner_name"
    },
    "receiver": {
        "clientId": "STUDIO_2"
    },
    "messageType": "createPerson",
    "payload": {
            "firstName": "Max",
            "lastName": "Mustermann",
            "id": "12b-1350",
            "email": "max.mustermann@gmx.de",
            "rfidList": ["12345678902345"],
            "street": "Teststrasse 1",
            "zipCode": "45678",
            "city": "Neudorf",
            "imageData: "/9j/4AAQSkZJRgABA ... "
            // Pictures are base64 coded byte array‘s 
    }
}
```
### Response

The receiver of a message always has to send a response to the sender. This response consists of the received message itself, extended by the “receivedOn” field. 
In the case of a successfully received and processed message, the sender will receive a statuscode 200 OK response. 
In case of an error, the response body will include the “errorMessage” field, which contains information about the error.

||Type|Description|Required
---|---|---|---
receivedOn|string|Incoming timestamp of the message (ISO 8601 format).|Yes
errorMessage|string|Errorinformation |No

According to the example message above and in case of a successfully processing, the response will look like:

```
{
    "id": "088eee45-0935-4e61-a91d-c1f0d6561120",
    ...
    "payload": {
        ...
    },
    "receivedOn": "2017-09-28T09:03:33.7486450Z"
}
```