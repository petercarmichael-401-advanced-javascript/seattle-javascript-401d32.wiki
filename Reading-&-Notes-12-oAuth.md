# oAuth

##Auth as a service

- Oauth is a standard
1. You have to create an "app" on the Oauth providers system
2. Redirect URI - A Uri to your service, you need to make sure the route is open for them
3. Client ID, a handshake credential that identifies your application as one that is authorized to use the auth providers Oauth.
4. Client Secret - server side credential that really makes sure your app is who You say you are
5. Scopes - what information, does your app need from the auth service

## 4 Roles
- **Client:** front end that attempts to make use of user info
- **The Authorization Server:** the Oauth services server
- **Resource Server:** this is your app server that has protected resources
- **The User:** This is the owner of both the auth servers account info and the owner of the resource servers info

1. Client (a) -> request for Grant Code
2. Auth Server -> resource server, sure heres your code @ your redirect
3. Resource Server -> received code, make request (with req.token) for the token to the auth server (includes client secret)
4. Auth Server -> once that passes, send (res.token) token to resource server
5. Client -> makes request to resource server on user behalf

![](https://imgur.com/gallery/GRo3SC0)
