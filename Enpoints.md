## /
### GET
Returns
```yaml
[
    x-epi 
]
```
## /x-epi
### GET
Returns
```yaml
[
    files, 
    schedules, 
    playlists, 
    config, 
    status, 
    info
]
```
## /x-epi/files
### GET
Returns a list of the audio files currently on the machine
### POST
Uploads a file to the machine

## /x-epi/schedules
### GET
Returns a list of the schedules currently on the machine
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
