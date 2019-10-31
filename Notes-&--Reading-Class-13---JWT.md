#JWT - JSON Web Tokens
- JWTs are a standard type of web token used for verification in the authentication and authorization process. It is trusted because it is digitally signed. They can be signed with a secret or with a public/private key.

- They have lots of options that you can pass into the payload of the token, including general user data and expires settings.

- The structure consists of three parts: Header, Payload, Signature

## Header
- consists of two parts, the type of token, which is JWT, and the signing algorithm used.

## Payload
- This contains info about the user, and additional data.

## Signature
- The signature is the encoded header, the encoded payload, and a secret, and then hash them together.