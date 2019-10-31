## Authorization

### What do we have so far?
- Authentication: As a user, Who are you?
- Basic Auth (String Based): Signup: Give us information / credentials -> take those credentials and create a user from those credentials, and send back a token. 
- Sign In: They give us encoded username/email, and their password
- Decode their credentials, Query the DB, If a user is found we compare the password with their encrypted password, send them their token.
- Oauth: Using a third party server to handle the authentication process (Who the user is)
1. Click a link saying that the client wants to use the service, but the user needs to give them some credentials. Is that something you (oAuth) can do?
2. Client says, surrender your credentials
3. Oauth will send an authorization code to the resource server.
4. Resource sends a request to Oauth, asking for a token
5. Oauth service gives our token -> Resource server requests user info with token.

### Bearer (token) Authentication
- User makes a request using a token
- If token checkout out, we send them their requested resources.

## Authorization
- Global Authorization Standard
- Maybe we don't want all of our users to be able to do everything?
- List of Roles
- List of Capabilities: Read, Write, Update, Delete
- What does this mean for our backend?
- What does this mean for our frontend? - conditionally render items in our forms / buttons / menus
- This is token based.





