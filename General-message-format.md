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