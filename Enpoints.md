The API has the following endpoints and methods.

## /
### GET
Returns the base path

**HTTP Status Code** 200

**Body** application/json
```yaml
[
    x-epi/ 
]
```
## /x-epi
### GET

Returns a list of paths available from this API

**HTTP Status Code** 200

**Body** application/json
```yaml
[
    files/, 
    schedules/, 
    playlists/, 
    config/, 
    status/, 
    info/,
    power/
]
```
## /x-epi/files
### GET
Returns a list of the audio resources currently on the machine

**HTTP Status Code** 200

**Body** application/json
```yaml
[
    {
        "label": string - a human readable title of the audio resource
        "uid": string - the unique identifier for the audio resource
    },
]
```
### POST
Uploads one audio resource to the machine

**Body** multipart/form-data
* label - string - a human readable title of the audio resource
* description - string - a user entered description of the audio resource
* file - file - the file containing the audio

**HTTP Status Code** 201

The audio resource has been uploaded successfully

**Body** application/json
```yaml
{
    "result": boolean - true if this particular audio resource was uploaded,
    "uid": string - the unique id of the resource if it was uploaded,
    "details": 
    {
        "channels": integer - the number of audio channels,
        "created": string - iso date and time the resource was created,
        "description": string -  user entered description,
        "format": 
        {
            "subtype": string - the number of bits/sample and whether the sample is an int/float etc,
            "type": string - the type of audio file (wav, mp3, flac etc)
        },
        "label": string - a human readable title,
        "length": integer - length of the audio file in milliseconds,
        "locked": boolean - true if the file is locked because it is playing or queued to play,
        "path": string - the path to where the file lives on the Pi,
        "samplerate": integer - the sample rate of the audio file in Hz,
        "type": string - the resource type (either sndfile or mp3),
        "uid": string - the unique id of the resource,
        "valid": boolean - true if the file associated with the resource is valid audio
    }             
}
```
**HTTP Status Code** 400

The data sent to the endpoint was incorrect ins some way

**Body** application/json
```yaml
{
    "result": boolean - false, 
    "reason": [ an array of strings giving the reasons for the failure ]
}
```
**HTTP Status Code** 409

An audio resource already exists on the server with the given label or the server could not create a unique id

**Body** application/json
```yaml
{
    "result": boolean - false, 
    "reason": [ an array of strings giving the reasons for the failure ]
}
```
## /x-epi/files/{fileid}
### GET
Returns the details of a particular audio resource

**URI Parameters** fileId: required(string - pattern: ^[0-9a-f]{8}-[0-9a-f]{4}-[1-5][0-9a-f]{3}-[89ab][0-9a-f]{3}-[0-9a-f]{12}$)

**HTTP Status Code** 200 

Returned when the audio resource exists

**Body** application/json
```yaml
{
    "channels": integer - the number of audio channels,
    "created": string - iso date and time the resource was created,
    "description": string -  user entered description,
    "format": 
    {
        "subtype": string - the number of bits/sample and whether the sample is an int/float etc,
        "type": string - the type of audio file (wav, mp3, flac etc)
    },
    "label": string - a human readable title,
    "length": integer - length of the audio file in milliseconds,
    "locked": boolean - true if the file is locked because it is playing or queued to play,
    "path": string - the path to where the file lives on the Pi,
    "samplerate": integer - the sample rate of the audio file in Hz,
    "type": string - the resource type (either sndfile or mp3),
    "uid": string - the unique id of the resource,
    "valid": boolean - true if the file associated with the resource is valid audio
}
```
**HTTP Status Code** 404
Returned when the audio resource does not exist
**Body** application/json
```yaml
{
    "code": 404,
    "error": "Not Found"
}
```

### PUT
Updates the resource (todo)

## /x-epi/schedules
### GET
Returns a list of the schedules currently on the machine

**HTTP Status Code** 200

**Body** application/json
```yaml
[
    {
        "label": string - a human readable title of the schedule
        "uid": string - the unique identifier for the schedule
    },
]
```

### POST
Uploads a new schedule to the machine

**Body** application/json
```yaml
{
    "label": string - a human readable title of the schedule
    "description": string - a description of the schedule
    "files":    
    [
        { 
            "uid": string - the unique identifier for the audio resource to play,
            "times_to_play": integer - the number of times to play the audio resource. -1 = keep playing,
            "cron": string - when to play the audio resource in Cron format
        },...
     ],
    "playlists": 
    [
        { 
            "uid": string - the unique identifier for the playlist to play,
            "times_to_play": integer - the number of times to play the playlist. -1 = keep playing,
            "cron": string - when to play the playlist in Cron format,
            "shuffle": boolean true to shuffle the playlist
        },...
     ]
}
```
**HTTP Status Code** 201

The schedule has been uploaded successfully

**Body** application/json
```yaml
{
    "result": boolean - true if this particular schedule was uploaded,
    "uid": string - the unique id of the resource that has been uploaded
}
```
**HTTP Status Code** 400

The data sent to the endpoint was incorrect in some way

**Body** application/json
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
**HTTP Status Code** 409

A schedule already exists on the server with the given label or the server could not create a unique id

**Body** application/json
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

## /x-epi/schedules/{scheduleId}
### GET
Returns the details of a particular schedule

**URI Parameters** scheduleId: required(string - pattern: ^[0-9a-f]{8}-[0-9a-f]{4}-[1-5][0-9a-f]{3}-[89ab][0-9a-f]{3}-[0-9a-f]{12}$)

**HTTP Status Code** 200

Returned when the schedule exists

**Body** application/json
```yaml
{
    "created": string - iso date and time the resource was created,
    "description": string -  user entered description,
    "label": string - a human readable title,
    "locked": boolean - true if the file is locked because it is playing or queued to play,
    "type": "schedule",
    "uid": string - the unique id of the resource,
    "files":    
    [
        { 
            "uid": string - the unique identifier for the audio resource to play,
            "times_to_play": integer - the number of times to play the audio resource. -1 = keep playing,
            "cron": string - when to play the audio resource in Cron format
        },...
     ],
    "playlists": 
    [
        { 
            "uid": string - the unique identifier for the playlist to play,
            "times_to_play": integer - the number of times to play the playlist. -1 = keep playing,
            "cron": string - when to play the playlist in Cron format,
            "shuffle": boolean true to shuffle the playlist
        },...
     ]
}
```
**HTTP Status Code** 404
Returned when the schedule does not exist
**Body** application/json
```yaml
{
    "code": 404,
    "error": "Not Found"
}
```

### PUT
todo

## /x-epi/playlists
### GET
Returns a list of the playlists currently on the machine

**HTTP Status Code** 200

**Body** application/json
```yaml
[
    {
        "label": string - a human readable title of the playlist
        "uid": string - the unique identifier for the playlist
    },
]
```

### POST
Uploads a new playlist to the machine

**Body** application/json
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
**HTTP Status Code** 201

The playlist has been uploaded successfully

**Body** application/json
```yaml
{
    "result": boolean - true if this particular playlist was uploaded,
    "uid": string - the unique id of the resource that has been uploaded
}
```
**HTTP Status Code** 400

The data sent to the endpoint was incorrect in some way

**Body** application/json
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
**HTTP Status Code** 409

A playlist already exists on the server with the given label or the server could not create a unique id

**Body** application/json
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

## /x-epi/playlists/{playlistId}
### GET
Returns the details of a particular playlist

**URI Parameters** playlistId: required(string - pattern: ^[0-9a-f]{8}-[0-9a-f]{4}-[1-5][0-9a-f]{3}-[89ab][0-9a-f]{3}-[0-9a-f]{12}$)

**HTTP Status Code** 200

Returned when the playlist exists

**Body** application/json
```yaml
{
    "created": string - iso date and time the resource was created,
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
**HTTP Status Code** 404

Returned when the playlist does not exist

**Body** application/json
```yaml
{
    "code": 404,
    "error": "Not Found"
}
```

### PUT
todo



## /x-epi/status
### GET
Returns the current playing status of the machine

**HTTP Status Code** 200

**Body** application/json

If no resource is being played
```yaml
{
    "player": "Stopped"
}    
```
If a resource is playing
```yaml
{
    "player": "Running",
    "resource": 
    {
         "type": string - one of "sndfile", "mp3file", "playlist", "schedule",
         "uid": string the unique identifer for the resource,
         "label": the human readable title of the resorce
    },
    "status" : 
    {
        "action" : string - one of "Playing" or "Idle",
        "playing" : (only shown if "action"="Playing)
        {
            "length" : integer - the length of the audio resource currently playing in milliseconds,
            "loop" : integer - the number of times the audio resource has been sequentially played,
            "path" : string - full path to the audio resource on the server
            "started_at" : string - iso date and time of when the audio resource started playing
            "time" : integer - the number of milliseconds the player is through the audio resource,
            "uid" : string - the unique identifer of the audio resource
        },
        "time" : string - the current time in ISO date/time format
    }
}    
```


### PUT
Starts or stops the player

**Body** application/json

To start the player
```yaml
{
    "command": "play",
    "type": string - the type of resource to play one of "file", "schedule" or "playlist",
    "uid": string the unique identifer for the resource to play,
    "times_to_play": integer - the number of times to play the resource (not needed if type is "schedule"),
    "shuffle": boolean - whether to shuffle the playlist or not (only needed if type is "playlist")
}
```
To stop the player
````yaml
{
    "command": "stop"
}
````


## /x-epi/config
### GET
todo
### PATCH
todo

## /x-epi/info
### GET
todo
## /x-epi/power
### GET
todo
### PUT
todo
