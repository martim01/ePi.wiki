# /x-epi/files/{fileid}
## GET
Returns the details of a particular audio resource

**URI Parameters** fileId: required(string - pattern: ^[0-9a-f]{8}-[0-9a-f]{4}-[1-5][0-9a-f]{3}-[89ab][0-9a-f]{3}-[0-9a-f]{12}$)

### HTTP Status Code: 200 

Returned when the audio resource exists

**Body:** application/json
```yaml
{
    "channels": integer - the number of audio channels,
    "created": string - iso date and time the resource was created,
    "modified": string - iso date and time the label/description of the resource was last modified,
    "file_modified": string - iso date and time showing when the file was last modified,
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
### HTTP Status Code: 404
Returned when the audio resource does not exist

**Body:** application/json
```yaml
{
    "code": 404,
    "error": "Not Found"
}
```


## PATCH
Updates the meta-data associated with the audio file
_todo_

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

## PUT
Replaces the audio file for this resource
_todo_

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

**URI Parameters** fileId: required(string - pattern: ^[0-9a-f]{8}-[0-9a-f]{4}-[1-5][0-9a-f]{3}-[89ab][0-9a-f]{3}-[0-9a-f]{12}$)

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
    ],
    "details": (optional) shows the schedules and/or playlists the file is referenced by.
    {
        "playlists":
        [
            {
                "label": string - label of playlist,
                "uid": string - the unique identifier of the playlist
            },...
        ],
        "schedules":
                [
            {
                "label": string - label of schedule,
                "uid": string - the unique identifier of the schedule
            },...
        ]
    }
}
```