### Project Implementation

We will be implementing the [MEAN](https://en.wikipedia.org/wiki/MEAN_(software_bundle)) stack to implement our project. The Client will be done in [Ionic 2](http://ionicframework.com/) which uses [AngularJS](https://angular.io/) to create hybrid web/mobile apps for Android, iOS, and web. The Backend/Server will be using [Node.js](https://nodejs.org/en/) and  [Express](https://expressjs.com/) to perform logic for all of our routes, and use [PassportJS](http://passportjs.org/) for user authentication. We will use [MongoDB](https://www.mongodb.com/) as our database for storing user credentials and messages. Lastly, we will be using [CryptoJS](https://github.com/brix/crypto-js) for key encryption (sha256) and openssl.


### Project Flow / Use Case

Users will open the client and create an account so they may be authenticated in the future. Before the user credentials are saved in the server, users will be asked to give a decryption key, that can not be lost, as it will not be stored in the server. After a decryption key is entered and saved, and encryption key will be created. The user credentials, and encryption key is then sent to the server to create a new user, and a session token is returned to the client. Then the user may send a message to another user. Once a user types his message, and presses "send" the original message will begin to be encrypted. The client will then GET the encryption keys for all the sender and each receiver, and create encrypted copies for the sender and each receiver. The encrypted copies are then sent with a POST request to the server to be stored for when they are requested by the user. Once the user requests messages from a conversation, the client will GET all associated messages from the conversation associated to the user, and will use the decryption key that is stored on the client that was entered by the user on login to decrypt the messages.

### Schema Definitions

````javascript
var userSchema = {
    id: "int",
    encryptionKey: "string",
    userName: "string",
    passwordSalt: "string",
    friends: ["int"]
}

var messageSchema = {
    id: "int",
    encryptedMessage: "string",
    senderId: "int",
    receiverId: ["int"]
}
````

### Adversial Model

### Application Properties

*What exactly your chat app does, any extra features such as group chatting capability?*

*What platform and languages you'll be using (standalone app, web app, mobile, ...)*

*A high overview of how you intend to implement your RESTful server*

### Assests and Stakeholders

### Complete Description of our Solution

### Full Rigorous Analysis

### Possible Vulnerabilities

### Project Questions (FAQ):

1. How are we going to develop a secure, authenticated way of communicating with between the client and the server?
   
a) Who will be our adversaries?
      
People that will try to obtain database information from the outside and developers inside that can sabotage our projects.

b) How will we secure our endpoints for communications between client and server?

c) What are some of the attack surfaces that arise for our software?

2. How are we going to Design an end-to-end encrypted messenger between two clients and server.

### Related Previous Work


