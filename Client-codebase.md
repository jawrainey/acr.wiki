The [client codebase](https://github.com/jawrainey/acr/blob/master/client/client.py) enables direct audio communication between participants (citizen and researcher) through the interaction with the server [REST API](https://github.com/jawrainey/acr/wiki/Server-codebase#rest-api). The client performs operations on local audio files that are acquired through the REST web service every [60 minutes](https://github.com/jawrainey/acr/blob/master/client/client.py#L307).

## Features

Core features offered by the client were created to enable asynchronous audio communication through [bespoke hardware](https://github.com/jawrainey/acr/wiki). To interact with the hardware, [callbacks](https://github.com/jawrainey/acr/blob/master/client/client.py#L308-L321) are used that invoke public methods (the features described below) when the user wishes to perform a specific action, each of which are detailed in turn:

### [State](https://github.com/jawrainey/acr/blob/master/client/client.py#L173-L201)

A member data structure [stores](https://github.com/jawrainey/acr/blob/master/client/client.py#L8-L16) the paths to all messages (read/unread) for each matched user, the [path to the current selected message](https://github.com/jawrainey/acr/blob/master/client/client.py#L19-L20) and [current matched user](https://github.com/jawrainey/acr/blob/master/client/client.py#L17-L18). These are used to keep track of who the user is messaging, and to ensure playback of audios is in the correct order. This data structure is populated on  [initialisation](https://github.com/jawrainey/acr/blob/master/client/client.py#L307) and [automatically updated](https://github.com/jawrainey/acr/blob/master/client/client.py#L173-L201) every 60 minutes.

The `update_state` method is the core construct of the client object as it utilises private methods to: download all un-read messages for all matched users (so that if a user pressed the `switch user` button, then they will have the latest message). To download un-read messages, another method counts the number of messages the user has on their machine for comparison with that known by the server, as described in the [conversation structure section](https://github.com/jawrainey/acr/wiki/Conversation-structure). 

### [Record](https://github.com/jawrainey/acr/blob/master/client/client.py#L41-L76)

Invokes [arecord](http://linuxcommand.org/man_pages/arecord1.html) with specified hardware for the length of time the user _holds_ the record button, saving the audio message to the _current_message_ path, and uploading the message through the [REST API](https://github.com/jawrainey/acr/wiki/Server-codebase#rest-api) when the button is released. This implementation currently does _not_ use callbacks, and therefore must manually [keep track](https://github.com/jawrainey/acr/blob/master/client/client.py#L29) of the button state and kill `arecord` when necessary. 

### [Play](https://github.com/jawrainey/acr/blob/master/client/client.py#L78-L99)

Invokes [aplay](http://linux.die.net/man/1/aplay) on the _current message_, and is also used by the _next_ and _previous_ methods, hence it only plays the current message if none have been provided.

### [Next](https://github.com/jawrainey/acr/blob/master/client/client.py#L101-L128)

Plays the next unread (if any) for the matched user, removing the played audio from the unread list, otherwise plays the next read message in the known state, including looping back if the start or end of the read list has been reached. The current message is updated to the one selected and being played.

### [Previous](https://github.com/jawrainey/acr/blob/master/client/client.py#L130-L142)

Plays and updates the current message using the _current message_ index to select the previous. Only read messages are selected.

### [Users](https://github.com/jawrainey/acr/blob/master/client/client.py#L144-L171)

Switched the current matched user to the next if any exist, then updates the internal state (_current matched user_ and _current message_) so that messages for that matched user will be sent, received and played back. This method incorporates loopback if the end of the list is reached, similar to the next feature above.