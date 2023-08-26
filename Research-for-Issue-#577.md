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

### Json Web Tokens (JWTs)

#### What is a Json Web Token?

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

#### How are JWTs used in API Auth?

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

#### How does connexion use JWTs for authentication?

To enable JWT authentication, add a security schema to the OpenAPI spec and register a `x-bearerInfoFunc` function.

The `connexion` library enforces JWT authentication for the specified endpoints by invoking the `x-bearerInfoFunc` function before invoking the endpoint. The HTTP request will exit early with an `401` authentication error if the `x-bearerInfoFunc` raises an unhandled exception or if it returns `None`

```python
# jose is a 3rd party library with 
# cryptography implementations
from jose import JWTError, jwt

def example_x-bearerInfoFunc(token: str) -> dict:
  '''
  JWT authentication methods accept the JWT token str
  and expects a dictionary containing the JWT payload
  as a dictionary. This JWT payload will be sent to
  the endpoint handler as a `token_info` positional
  parameter

  Return None if the authentication failed.
  '''
  try:
    token_body = jwt.decode(token, JWT_SECRET, algorithms=[JWT_ALGORITHM])
  except:
    # option 1 Raise an exception
    # If you do this, then you need to register a custom
    # handler for that exception type with connexion, to 
    # return a 401. Otherwise a 5xx will be returned
    # option 2, just pass None. connexion will return 401 err
    return None
```

#### Compare Asymmetric vs Symmetric JWT approaches

If a single service is both issuing a token and verifying it then a symmetric algorithm is easier to setup and manage. The service only requires a single private key, and no public key distribution is required.

If multiple services need to verify, or if you require 3rd party services to use the JWTs for authentication, then an asymmetric approach is preferred. Private keys should not be shared with 3rd party services and sharing private keys amongst multiple internal services is challenging to do securely and generally not recommended.

### How does AWS Cognito work?

Here is an example response from a successful AWS Cognito sign in.

```json
{
  "token": 
  "eyJraWQiOiJLclpCb0JIQlZPYXJtSmJ1aWN0VnRQdVI5dkZSMCtUYkplOWV2U2hjeUVRPSIsImFsZyI6IlJTMjU2In0.eyJzdWIiOiJkMzQzZGE2Ni05NjQ2LTRjYWUtYjJlMC1mMDBhNjM2YTAwODciLCJpc3MiOiJodHRwczpcL1wvY29nbml0by1pZHAudXMtZWFzdC0xLmFtYXpvbmF3cy5jb21cL3VzLWVhc3QtMV90WTEyT1E4OXkiLCJjbGllbnRfaWQiOiI1cXJscDVpaGV1N3BsMGJnMTZmbjRkdGRsayIsIm9yaWdpbl9qdGkiOiJmMzc5MzljNy04OWUzLTQzOGMtODAwOC0xMzBiODVmMGExMzkiLCJldmVudF9pZCI6IjQyNzA4NTExLTg3MzctNDNlNi04OTMwLTY4ZmUyZTljNTkxMSIsInRva2VuX3VzZSI6ImFjY2VzcyIsInNjb3BlIjoiYXdzLmNvZ25pdG8uc2lnbmluLnVzZXIuYWRtaW4iLCJhdXRoX3RpbWUiOjE2OTMwMzQyMDUsImV4cCI6MTY5MzAzNjAwNCwiaWF0IjoxNjkzMDM0MjA1LCJqdGkiOiI1ZDA2MDBlNC04Mzg0LTQyNDYtOWYyZS0wNTcxNmNkOWQxNmYiLCJ1c2VybmFtZSI6ImQzNDNkYTY2LTk2NDYtNGNhZS1iMmUwLWYwMGE2MzZhMDA4NyJ9.LkvIZEDflgE7jIjWE7AWHJ6Oc_5IMLZE03KK6mHvNzmvWthX9X_hUDEnF3SsTWd7ySUPktj9n7XkE3OxN2XpyrD9cmQSVI7S3tTt-dMCDh8yKTeUxhqGqR5eOCCyZelloSv64MUMtJ9-raiWECq8rz77jHOaX18oWI4RIvUOQHer5_-OvT715SsA1wEXGm3zzUPa5tcK8OWZP7pay4u_Qf77yH7s1ThsttXwrUQ0E84Qc4xKAgkL5GUnuOffkTj3vph1gEMb1Tkw12ruYZl5WK2fFMirrqTGacfr9cTLaYFi9TGSlM_lYwjNndb61pUz-rGikaNinGfPRo6zDEgXwA",
  "user": {
    "email": "9mm4err7@duck.com"
  }
}
```

The call to `botoClient.get_user` returns this. I wonder how much overlap this has with the decoded JWT. If the overlap is high enough we can avoid an API call here.

```python
{
  'Username': 'd343da66-9646-4cae-b2e0-f00a636a0087', 
  'UserAttributes': [
    {'Name': 'sub', 'Value': 'd343da66-9646-4cae-b2e0-f00a636a0087'},
    {'Name': 'email_verified', 'Value': 'true'},
    {'Name': 'email', 'Value': '9mm4err7@duck.com'}
  ], 
  'ResponseMetadata': 
    {
      'RequestId': '174771f8-9b16-4784-a4c8-35ebb6bcd566', 
      'HTTPStatusCode': 200, 
      'HTTPHeaders': {...}, 
      'RetryAttempts': 0
    }
}
```

#### What information does an AWS signin/signup request return?

### How does our current authentication system work?

The authentication strategies are slightly different between the frontend and backend.

#### Backend API

The backend OpenAPI spec has a single JWT security scheme, applied to four endpoints.

```yaml
  securitySchemes:
    jwt:
      type: http
      scheme: bearer
      bearerFormat: JWT
      x-bearerInfoFunc: openapi_server.controllers.security_controller.requires_auth
  /auth/user: # An example secured endpoint
    get:
      description: Gets current user
      operationId: user
      responses:
        "200":
          content:
            application/json:
              schema:
                $ref: "../../openapi.yaml#/components/schemas/ApiResponse"
          description: successful operation
      tags:
        - auth
      x-openapi-router-controller: openapi_server.controllers.auth_controller
      security:
        - jwt: ["secret"]
```

This is our current authentication method. It performs authentication by 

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
