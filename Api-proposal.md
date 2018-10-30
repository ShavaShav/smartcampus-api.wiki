Welcome to the smartcampus-api wiki!
Subject to change

## API routes

| Endpoint                         | HTTP Verb | Description                                           | Auth? | Response          | Roadmap | 
|----------------------------------|-----------|-------------------------------------------------------|-------|-------------------|---------| 
| /api/user/login                  | POST      | Login                                                 | No    | Auth              | v1      | 
| /api/user                        | GET       | Get current user                                      | Yes   | User              | v1      | 
| /api/user                        | PUT       | Update current user                                   | Yes   | User              | v3      | 
| /api/user                        | DELETE    | Delete current user                                   | Yes   | None              | v3      | 
| /api/events                      | GET       | "Get list of events, sorted by most recently posted." | No    | Multiple events   | v1      | 
| /api/events/{id}                  | GET       | Get an event                                          | No    | Event             | v1      | 
| /api/events/{id}                  | POST      | Create an event                                       | Yes   | Event             | v1      | 
| /api/events/{id}                  | PUT       | Update an event                                       | Yes   | Event             | v2      | 
| /api/events/{id}                  | DELETE    | Delete an event                                       | Yes   | None              | v1      | 
| /api/user/{id}                   | GET       | Get user profile                                      | No    | User              | v2      | 
| /api/user/{id}/friend            | PUT       | Friend user                                           | Yes   | User              | v2      | 
| /api/user/{id}/friend            | DELETE    | Unfriend user                                         | Yes   | User              | v2      | 
| /api/events?=                    | GET       | Parameters for sorting/filtering                      | No    | Multiple events   | v2      | 
| /api/event/{id}/comment          | POST      | Create a comment for event                            | Yes   | Comment           | v2      | 
| /api/event/{id}/like             | PUT       | Like an event                                         | Yes   | Event             | v2      | 
| /api/event/{id}/like             | DELETE    | Unlike an event                                       | Yes   | Event             | v2      | 
| /api/event/{id}/attend           | PUT       | Attend an event                                       | Yes   | Event             | v2      | 
| /api/event/{id}/attend           | DELETE    | Unattend an event                                     | Yes   | Event             | v2      | 
| /api/friends                     | GET       | Get list of friends                                   | Yes   | Multiple users    | v3      | 
| /api/comment/{id}          | PUT      | Update a comment                            | Yes   | Comment           | v3      | 
| /api/comment/{id}          | DELETE    | Delete a comment                            | Yes   | Comment           | v2      | 
| /api/comment/{id}/like     | POST      | Like a comment                            | Yes   | Comment           | v4      | 
| /api/comment/{id}/comment  | POST      | Reply to a comment                            | Yes   | Comment           | v4      | 

## JSON Responses

Make sure you set header to `Accept: application/json` when expecting a JSON response

### Auth
```
{ 
    "token" : "KJ43K4L4K34J2L3K4N"
}
```
 
### User
```
{ 
    "user" : 
    {
        "username" : "Zach",
        "email" : "zach@smartcampus.com",
        "image" : "/path/to/image.jpg"
    }
}
```

### Multiple Users
```
{ 
    "users" : [{
        "<user profile objects>"
    }]
}
```

### Comment
```
{
    "comment" :
    {
        "id" : "1",
        "createdAt": "2016-02-18T03:22:56.637Z",
        "updatedAt": "2016-02-18T03:22:56.637Z",
        "author" : {
            "username" : "Zach",
            "email" : "zach@smartcampus.com",
            "image" : "/path/to/image.jpg"
        },
        "body" : "Blah blah blah",
        "likes" : [
            {multiple user objects}
        ],
        "comments" : [
            {multiple comment objects}
        ],    
    }
}
```

### Event
```
{
    "event" :
    {
        "id" : "1",
        "createdAt": "2016-02-18T03:22:56.637Z",
        "updatedAt": "2016-02-18T03:22:56.637Z",
        "author" : {
            "username" : "Zach",
            "email" : "zach@smartcampus.com",
            "image" : "/path/to/image.jpg"
        },
        "date" : "2016-02-24",
        "time" : "16:45",
        "location" : "Erie Hall",
        "body" : "Blah blah blah",
        "link" : "http://myevent.com/",
        "likes" : [
            {multiple user objects}
        ],
        "comments" : [
            {multiple comment objects}
        ],
        "attendees" : [
            {multiple user objects}
        ],
        "tags" : ["School event", "Free"]
    }
}
```
 
### Multiple events
```
{
    "events" : [{
        "<event objects>"
    }]
}
```
