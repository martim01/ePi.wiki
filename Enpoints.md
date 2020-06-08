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
    "details" : {
                    "channels" : integer - the number of audio channels,
                    "created" : string - iso date and time the audio resource was created,
                    "description" : string -  user entered description,
                    "format" : 
                    {
                        "subtype" : string - the number of bits/sample and whether the sample is an int/float etc,
                        "type" : string - the type of audio file (wav, mp3, flac etc)
                    },
                    "label" : string - a human readable title,
                    "length" : integer - length of the audio file in milliseconds,
                    "locked" : boolean - true if the file is locked because it is playing or queued to play,
                    "path" : string - the path to where the file lives on the Pi,
                    "samplerate" : integer - the sample rate of the audio file in Hz,
                    "type" : string - the resource type (either sndfile or mp3),
                    "uid" : string - the unique id of the resource,
                    "valid" : boolean - true if the file associated with the resource is valid audio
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
    "channels" : integer - the number of audio channels,
    "created" : string - iso date and time the audio resource was created,
    "description" : string -  user entered description,
    "format" : 
    {
        "subtype" : string - the number of bits/sample and whether the sample is an int/float etc,
        "type" : string - the type of audio file (wav, mp3, flac etc)
    },
    "label" : string - a human readable title,
    "length" : integer - length of the audio file in milliseconds,
    "locked" : boolean - true if the file is locked because it is playing or queued to play,
    "path" : string - the path to where the file lives on the Pi,
    "samplerate" : integer - the sample rate of the audio file in Hz,
    "type" : string - the resource type (either sndfile or mp3),
    "uid" : string - the unique id of the resource,
    "valid" : boolean - true if the file associated with the resource is valid audio
}
```
**HTTP Status Code** 404
Returned when the audio resource does not exist
**Body** application/json
```yaml
{
    "code" : 404,
    "error" : "Not Found"
}
```

## /x-epi/schedules
### GET
Returns a list of the schedules currently on the machine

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
Uploads a new schedule to the machine
## /x-epi/playlists
### GET
Returns a list of the playlists currently on the machine
### POST
Uploads a new playlist to the machine

## /x-epi/status
### GET
Returns the current playing status of the machine
### PUT
Starts or stops the player

## /x-epi/config
### GET
Returns the current configuration of the applications
### PATCH
Changes the configuration
## /x-epi/info
Methods: GET POST
