# WRRC -> Web Request & Response Cycle

HTTP : Hypertext Transfer Protocol
- the language that machines use to communicate over the web
- starts with a verb; get, host, patch, delete
- includes a location; localhost:3000, hosting address
- always has a request and response

## HTTP in a RESTful way
## REST - Representational State Transfer

- We want some data from out server, but we don't want the whole picture, we want some specific data.
- A design pattern, that utilizes HTTP.
## RESTfulness
- our HTTP verbs represent what action is being performed.
- GET (always for fetching)
- POST (always creating)
- PATCH/PUT (change item, replace an item)
- DELETE (removing)

## REST 
- Our location is always going to include a resource
- every resource we represent the functionality performed with a verb + resource

## Representing State
- Our backends are stateless, all they know is that they need to handle this one request
- They return the appropriate requested info
### The Client
- responsible for state
- traditionally saves this to its URL

#JSON Server

