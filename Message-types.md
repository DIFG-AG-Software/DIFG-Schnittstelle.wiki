# Common message types

Messages always consist of the message type to identify the action that has to be taken and the payload which includes the needed information to take the action.

## createPerson
The sender can force the receiver to create a person. The receiver has to take care about matching existing person data to avoid the creation of a person for more than one time.

### Payload

| | Type | Description | Required
---|---|---|---
id | string | Unique ID in the system of the sender | yes
firstName | string | Firstname | yes
lastName | string | Lastname | yes
gender | string | Gender: male or female | yes
dateOfBirth | string | Date of birth (format yyyy-mm-dd) | yes
rfidList | array<string> | List of according RFID token | yes
contractType | string | ID of the contract type | no
startOfContract | string | Date of the beginning of the contract (format yyyy-mm-dd). That means the start of training and supervision. | no
endOfContract | string | Date of the end oft he contract (format yyyy-mm-dd). That means the end of training and supervision. | no
contractActive | boolean | Contract is activ | no
street | string | Street | no
streetAdditional | string | Additional information to street | no
zipCode | string | zipCode | no
city | string | City | no
country | string | Country | no
phone | string | Phonenumber | no
mobile | string | Mobilenumber (cellphone) | no
fax | string | Fax | no
email | string | Email | no
skype | string | Skype-Contact | no
prospect | boolean | Is the person a prospect? | no
imageData | string | Image of the person as base64 coded byte-array | no
imageFormat | String | File extension of the imageData (jpeg, png, …) | no


## updatePerson
The sender can force the receiver to update data of a person, that has been created in the receiver’s system by a prior call of createPerson.

### Payload

| | Type | Description | Required
---|---|---|---
id | string | Unique ID in the system of the sender | yes

In addition the sender can add any changed data field. See payload of [createPerson](https://github.com/DIFG-AG-Software/DIFG-Schnittstelle/wiki/Message-types/_edit#createperson) for details.

## deletePerson

The sender can force the receiver to delete the data of a person.

### Payload

| | Type | Description | Required
---|---|---|---
id | string | Unique ID in the system of the sender | yes
