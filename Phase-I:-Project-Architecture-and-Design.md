|     Phase 1: Table Of Contents    |
|    ------------------------    |
|    [Project Presentation](#projectPresentation)    |
|    [Rigorous Analysis](#rigorousAnalysis) |
|    [Project Implementation](#projectImplementation)    |
|    [Project Flow / Use Case](#projectFlow)    |
|    [Adversial Model](#adversialModel)    |
|    [Assets and Stakeholders](#assetsStakeholders)    |
|    [Possible Vulnerabilities](#possibleVulnerbilities)    |
|    [Attack Tree](#attackTree)    |
|    [Project Diagram](#diagram)    |
|    [Schema Definitions](#schemaDef)    |
|    [Related Previous Work](#relatedWork)    |


### <a name="projectPresentation"></a>Project Presentation
The presentation of this project, [is available here](https://docs.google.com/presentation/d/1WMzAX9UDbnBE9hWJrqEuSUN-hzCboMJbRTVN1TRlIJs/edit?usp=sharing)

### <a name="projectImplementation"></a>Project Implementation

We will be implementing the [MEAN](https://en.wikipedia.org/wiki/MEAN_(software_bundle)) stack to implement our project. The Client will be done in [Ionic 2](http://ionicframework.com/) which uses [AngularJS](https://angular.io/) to create hybrid web/mobile apps for Android, iOS, and web. The Backend/Server will be using [Node.js](https://nodejs.org/en/) and  [Express](https://expressjs.com/) to perform logic for all of our routes, and use [PassportJS](http://passportjs.org/) for user authentication. We will use [MongoDB](https://www.mongodb.com/) as our database for storing user credentials and messages. We will be using [OpenPGP](https://openpgpjs.org/) for key encryption and openssl. Lastly, we will be using [Let’s Encrypt](https://letsencrypt.org/) for certified certificates.

### <a name="projectFlow"></a>Project Flow / Use Case

Users will open the client and create an account so they may be authenticated in the future. Before the user credentials are saved in the server, users will be asked to give a decryption key, that can not be lost, as it will not be stored in the server. After a decryption key is entered and saved, and encryption key will be created. The user credentials, and encryption key is then sent to the server to create a new user, and a session token is returned to the client. The user will then add another user as a “friend”. The user will request the other user to add as a friend, which will allow the user to have access to their encryption key. Once the other user accepts, the encryption key will be available for the user. This encryption key will be stored on the device, and validated against the server in the event of a server hijacking. If desired, the two users can confirm they have the right encryption key, as it will be displayed as a human-readable string on the user’s devices. Then, the user may send a message to the other user. Once a user types his message, and presses "send" the original message will begin to be encrypted. The client will then GET the encryption keys for all the sender and each receiver, verify that the GET request’s certificate came from our server, and create encrypted copies for the sender and each receiver. The encrypted copies are then sent with a POST request to the server to be stored for when they are requested by the user. Once the user requests messages from a conversation, the client will GET all associated messages from the conversation associated to the user, and will use the decryption key that is stored on the client that was entered by the user on login to decrypt the messages.

### <a name="adversarialModel"></a>Adversarial Model

We have 3 types of adversaries: Online Outsiders, Online Insiders, and Offline Outsiders 

* **Online Outsiders** - Online Outsiders will attempt to perform attacks such as [“Man In The Middle”](https://en.wikipedia.org/wiki/Man-in-the-middle_attack) attacks, However, since we will be using Let’s Encrypt for SSL, there should be no way for the outsider to compromise the asset, without first breaking SSL.


* **Online Insiders** - Online Insiders will also attempt to do “Man In The Middle” attacks. However, since we are using OpenSSL with OpenPGP, we shall be verifying the certificate of the responses that we get are from our trusted server, therefore any request outside of the server shall not be accepted. Also, since users will have the ability to confirm with one another which encryption keys they are requesting from the server, this will also help to prevent “Man In The Middle” attacks. Insiders could attempt to download the database to retrieve all the messages. However, since the decryption key is never sent to the server, decrypting any message from a copy of the database will be nearly impossible, and take extremely long brute force times for individual messages.


* **Offline Outsiders** - Offline Outsiders, such as Mehrdad Aliasgari, can attempt to steal the User’s phone or attempt an evil maid attack. This is the only type of adversary we are not account for and the user of the application shall be fully responsible for such offline adversaries.

### <a name="applicationProperties"></a>Application Properties

*What exactly your chat app does, any extra features such as group chatting capability?*

Our chat application allows users to create an account, add friends, and send messages to one another. We will be supporting group messaging between accounts. The platforms and frameworks can be found in [Project Implementation](#projectImplementation), and a high overview of our api can be found in [Project Flow / Use Case](#projectFlow)

### <a name="assetsStakeholders"></a>Assets and Stakeholders

**Assets:**
* Facebook User Login Security Check List:
  * Never include your App Secret in client-side or decompilable code.
  * Sign all server-to-server Graph API calls with your App Secret
  * Use unique short-term tokens on clients
  * Don’t trust that access tokens in use by your app were actually generated by your app.
  * Use the state parameter when using the login dialog.
  * Use facebook’s official SDKs where possible
  * Reduce our app’s attack surface area by locking down our Facebook app settings.
* User’s information such as message, ID, and email.


**Stakeholders:**

* Users of the end-to-end encrypted messenger application

### <a name="possibleVulnerbilities"></a>Possible Vulnerabilities

As stated in the [Adversarial Model](#adversarialModel), our possible vulnerability would be offline outsiders. In the sense that, if someone were able to steal a user’s device, they would have access to the decryption key stored on the device. However, this is assuming this person understands how the device cache works, and how to access the devices internal files.

### <a name="attackTree"></a>Attack Tree

![Attack Tree AuRave](https://files.aaronthedev.com/$/yxzkb)

### <a name="diagram"></a>Project Diagram

![Projet Diagram AuRave](https://files.aaronthedev.com/$/4fen5)

### <a name="schemaDef"></a>Schema Examples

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

### <a name="relatedWork"></a>Related Previous Work
Aaron has used Let’s Encrypt on the past on his [personal projects](https://aaronthedev.com/#/), as well as developed web apps using the MEAN stack, such as [linkDrops](https://linkdrops.com/#/). Kumin, as well, is quite versed with the MEAN stack.

[WhatsApp Article](https://www.whatsapp.com/security/)

[Telegram Article](https://core.telegram.org/api/end-to-end)

[Surespot Article](https://www.surespot.me/documents/how_surespot_works.html)

### <a name="rigorousAnalysis"></a>Rigorous Analysis

**How are we going to provide message integrity:**

To provide message integrity we need to first obtain a certificate from a CA and secure our server using Transport Layer Security, also known as SSL. This allows us to check if a given request was made from our server and deny all request that was not made from our own server. We will also be using HMAC256

**How are we going to provide message confidentiality:**

To provide message confidentiality, we will be using OpenPGP. OpenPGP provides many modules for hashing, encrypting, and decrypting messages and objects.


**How are we going to provide user authentication:**

We are going to provide user authentication by using PassportJS and Facebook-Passport for OAuth 2.0. This will allow us to make sure the user is who he/she says he/she is.

**How are we going to generate the private and public keys:**

The private key will be generated by the user from the client and will be saved in the client, allowing no one but the user to know the private key. The public key will be generated from the private key by using OpenPGP's key generating modules, which will encrypt the private key and generate a new public key. Then the public key will be sent and stored to the server.


