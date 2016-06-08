A client-server architecture is used within the application; the client creates an audio message, then pushes it to the server who forwards it to the receiver when requested. Messages between users are therefore stored on their machines and also the server, which facilities local backup and playback as the audio-files can vary in length. Importantly, knowing _how many_ audio messages a user has is key to knowing what messages to forward. This also ensures each client in a conversation is not continually polling the server or has to be connected to have a conversation. 

Each user is given a [unique token](https://github.com/jawrainey/acr/blob/master/app/views.py#L29-L34) upon registration that is used [within by the client](https://github.com/jawrainey/acr/blob/master/client/client.py#L5) as a unique identify. This is what the `matches` API returns, and is how conversations are mediated through the server -- by passing messengers on to a receiver with the unique token. 

### Message storage

__Server:__ messages are stored in a sub-directory that is created by joining the unique tokens of the participants of a conversation. When a download is requested, all new messages are read into memory, zipped, then sent to the requesting user.

__Client:__ messages are stored in a single sub-directory that is named after the other member of the conversation. Files are written when recording an audio, then uploading through the [REST API](https://github.com/jawrainey/acr/wiki/Server-codebase#rest-api).