# Introduce API Endpoint Authentication

Introduce secure API endpoint authentication, so that only registered users can access our API. The selected authentication approach should be compatible with our current use of AWS Cognito, and should be integrated with the frontend app. We should not break any existing authentication code, such as the google OAuth.

## Requirements

* Add authentication to all endpoints that expose user data.
  * Endpoints must validate the identity of a user before responding to a request.
  * This PR will not include role base access, so all users will have the same level of access for now.
  * The authentication method should be compatible with AWS Cognito & our current authentication approach
* Use `connexion` to require authentication by updating the OpenAPI specification
* Design a system that allows developers to easily access and develop our api & app
* Integrate the authentication changes with the frontend app, if necessary
* Update existing test cases so they continue to work with our new changes
* Add new test cases to verify that endpoint access is denied when using unauthenticated HTTP requests

## Research Questions

### What is a Json Web Token (JWT)?

JWTs provide a URL safe way for transmitting claims between two clients. JWTs are encoded (not encrypted!) and digitally signed JSON messages that have three components:

1. A JSON body/claim.
   * This can be any JSON you want to send.
   * JWT payloads are typically called 'claims' since we can verify the sender's identity
2. A header with detailed metadata
   * The header is typically handled by JWT libraries
   * The header metadata is defined by the [RFC standard](https://datatracker.ietf.org/doc/html/rfc7519), and contains info about the signing algorithm
3. A signature, that can be used to authenticate the sender
   * The JSON body and header are 'signed' by using a private key to encrypt the two concatenated messages
   * The body and payload are base64 encoded before signing, to ensure the message is URL safe
   * When using an asymmetric algorithm like `RS256` the public key can be used to decrypt the message
     * i.e. private key owner signs, everybody can decrypt the message
   * When using a symmetric algorithm like `HS256` the private key can be used to encrypt and decrypt the message
     * i.e. The private key owner(s), and private key owner(s), can validate that a private key holder sent the message
     * This is often used with strategies like Diffie-Hellman key exchange, which can be used to negotiate a common private key between server & client
   * This ensures that the owner of the key sent the message. The message is validated by comparing the decoded body and header to the decrypted signature. If the key is correct and the data was not modified, then these two values will match
   * The signature also guarantees that neither the header or body where modified while the message was in transit, since any change to their data would change the resulting signature

A JWT looks like this:
`[Base64URL-encoded Header].[Base64URL-encoded Payload].[Signature]`

No public key is needed to decode the header or payload, so JWTs are not used to transmit sensitive data. They are, however, used to transmit ephemeral (time-sensitive) credentials if used in conjunction with HTTPS connections. The idea is that encrypted HTTPS communications are very hard to intercept and decrypt/hack on short time-scales, so unique credentials with a short timespans are considered to be safe to transmit with this setup.

### How are JWTs used in API Auth?

The JWT serves as a temporary, typically timestamped credential. The server can verify that it issued the JWT by using its private or public key. The standard JWT workflow looks like this. Once the token is expired the user will need to sign back in by providing their username & password.

```mermaid
graph TD;
    A[Client] -->|1. Login | B[Server]
    B -->|2. Generate JWT| B
    B -->|3. Return JWT| A
    A -->|4. Store JWT Locally| A
    A -->|5. Send Request<br>w/JWT in Header| B
    B -->|6. Verify JWT| B
    B -->|7. Token Valid?| C{Decision}
    C -->|8a. Yes| D[Perform Requested<br>Action]
    C -->|8b. No| E[Return Error]
    D -->|9a. HTTP Response| A
    E -->|9b. Error Response| A
```

JWTs are typically used by REST APIs to allow stateless access to authenticated user data. A user can be authenticated without first performing a user lookup, because the service only requires the private or public key to authenticate the JWT. Once authenticated, the JWT can be designed to store the essential user information required by the request to minimize database lookups.

The client never reads or modifies the JWT. They only store it and send it back to the server with each request.

#### Compare Asymmetric vs Symmetric JWT approaches

If a single service is both issuing a token and verifying it then a symmetric algorithm is easier to setup and manage. The service only requires a single private key, and no public key distribution is required.

If multiple services need to verify, or if you require 3rd party services to use the JWTs for authentication, then an asymmetric approach is preferred. Private keys should not be shared with 3rd party services and sharing private keys amongst multiple internal services is challenging to do securely and generally not recommended.

### How does AWS Cognito work?

#### What information does an AWS signin/signup request return?

### How does our current authentication system work?

The authentication strategies are slightly different between the frontend and backend.

#### Backend API

Most of the API endpoints are unauthenticated. This is not currently a problem since the unauthenticated endpoints don't contain sensitive data, yet. If you navigate to <http://dev.homeunite.us/api/ui> you can interact with most endpoints w/o authentication.

The user GET and DELETE methods are authenticated using Json Web Tokens.

#### Frontend App

Describe how the frontend app prevents you from navigating to authenticated urls. Does the frontend app already store JWTs?

### Describe the existing backend authentication endpoints

* `security_controller.requires_auth`
* `admin_controller.initial_sign_in_reset_password`
* `auth_controller.signUpHost`
* `auth_controller.signUpCoordinator`
* `auth_controller.signin`
* `auth_controller.resend_confirmation_code`
* `auth_controller.confirm`
* `auth_controller.signout`
* `auth_controller.token`
* `auth_controller.current_session`
* `auth_controller.refresh`
* `auth_controller.forgot_password`
* `auth_controller.confirm_forgot_password`
* `auth_controller.user`
* `auth_controller.private`
* `auth_controller.google`
* `auth_controller.confirm_signup`
* `auth_controller.invite`


## General Solution Plan

## Implementation Questions

### How do create a local db that is synchronized with AWS Cognito?

Not entirely sure this is necessary yet. But if we do need to use a local database to lookup user emails, then we will need to ensure that the local db is synchronized with the AWS cognito.
