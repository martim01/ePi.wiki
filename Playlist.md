# /x-epi/playlists/{playlistId}
## GET
Returns the details of a particular playlist

**URI Parameters:** playlistId: required(string - pattern: ^[0-9a-f]{8}-[0-9a-f]{4}-[1-5][0-9a-f]{3}-[89ab][0-9a-f]{3}-[0-9a-f]{12}$)

### HTTP Status Code: 200

Returned when the playlist exists

**Body:** application/json
```yaml
{
    "created": string - iso date and time the resource was created,
    "modified": string - iso date and time the resource was last modified,
    "description": string -  user entered description,
    "label": string - a human readable title,
    "locked": boolean - true if the file is locked because it is playing or queued to play,
    "type": "playlist",
    "uid": string - the unique id of the resource,
    "files":    
    [
        { 
            "uid": string - the unique identifier for the audio resource to play,
            "times_to_play": integer - the number of times to play the audio resource. -1 = keep playing,
        },...
     ]
}
```
### HTTP Status Code: 404

Returned when the playlist does not exist

**Body:** application/json
```yaml
{
    "code": 404,
    "error": "Not Found"
}
```

### PUT
Updates the playlist with the given {playlistId}

**Body:** application/json
```yaml
{
    "label": string - a human readable title of the playlist
    "description": string - a description of the playlist
    "files":    
    [
        { 
            "uid": string - the unique identifier for the audio resource to play,
            "times_to_play": integer - the number of times to play the audio resource. -1 = keep playing,
        },...
     ]
}
```
### HTTP Status Code: 200

The playlist has been updated successfully

**Body:** application/json
```yaml
{
    "result": boolean - true if this particular playlist was uploaded,

}
```
### HTTP Status Code: 400

The data sent to the endpoint was incorrect in some way

**Body:** application/json
```yaml
{
    "result": boolean - false, 
    "reason": 
    [ 
        an array of strings giving the reasons for the failure 
    ],
    "data": 
    { 
        the json that was sent to the server 
    }
}
```

### HTTP Status Code: 404

The playlist does not exist

**Body:** application/json
```yaml
{
    "result": boolean - false, 
    "reason": 
    [ 
        an array of strings giving the reasons for the failure 
    ],
    "data": 
    { 
        the json that was sent to the server 
    }
}
```

### HTTP Status Code: 409

A different playlist already exists on the server with the given label.

**Body:** application/json
```yaml
{
    "result": boolean - false, 
    "reason": 
    [ 
        an array of strings giving the reasons for the failure 
    ],
    "data": 
    { 
        the json that was sent to the server 
    }
}
```

### HTTP Status Code: 423
Returned when the system has been locked using the Status API endpoint

**Body:** application/json
```yaml
{
    "result": false,
    "reason": 
    [
        "the system is locked"
    ]
}
```
## DELETE
Deletes the resource

**URI Parameters** playlistId: required(string - pattern: ^[0-9a-f]{8}-[0-9a-f]{4}-[1-5][0-9a-f]{3}-[89ab][0-9a-f]{3}-[0-9a-f]{12}$)

### HTTP Status Code: 200 
Returned if the resource is deleted

**Body:** application/json
```yaml
{
    "result": true
}
```
### HTTP Status Code: 404
Returned when the resource cannot be found

**Body:** application/json
```yaml
{
    "result": false,
    "reason": 
    [
        string - reason for failure
    ]
}
```

### HTTP Status Code: 423
Returned when 
* the system has been locked using the Status API endpoint
* the resource has been locked as it is playing
* the resource has been locked as it is part of a playlist or schedule

**Body:** application/json
```yaml
{
    "result": false,
    "reason": 
    [
        string - reason for failure,
    ]
}
```