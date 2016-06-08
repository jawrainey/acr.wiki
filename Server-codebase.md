# Server codebase

The server hosts the recruiting website and REST API used by the clients. This wiki covers the implementation of each feature, detailing how it could be used by _you_ when modifying or writing your own client implementation or running the software yourself.

## REST API

The [API](https://github.com/jawrainey/acr/blob/master/app/api.py) provides three features that are used to mediate conversations between clients. You can test these locally by running the server (at `http://0.0.0.0:8080/`); a detailed description of each is provided to assist you when developing your own client implementation:

- /api/download [GET]
    - Description:
        - Provides a zip file of all __unread__ messages for a given conversation -- where the sender and receiver exist.
    - Parameters:
        - __sender:__ (unicode) unique token of the user who made the request
        - __receiver:__ (unicode) unique token of the other user in a conversation
        - __latest:__ (int) number of audio messages the sender has for the receiver in a conversation. This is used to detect the number of audio messages to be selected; the server selects most recent audios.
    - Returns: 
        - A zip file containing all unread audio messages in a conversation. This includes a single audio file.

- /api/upload [POST]
    - Description:
        - Uploads an audio message for a specified conversation -- where the sender and receive both exist.
    - Parameters:
        - __sender:__ (unicode) unique token of the user who made the request.
        - __receiver:__ (unicode) unique token of the other user in the conversation.
    - Returns:
        - (JSON) success message and 201 status code, otherwise 501 status code.

- /api/matches [GET]
    - Description:
        - Finds all the matches (paired conversations) for a given user.
    - Parameters:
        - __sender:__ (unicode) unique token of the user who made the request.
    - Returns:
        - (JSON) a list (`matches`) of individuals (unique tokens) that the sender is matched with.

## Database design

???

## Recruiting website

This website uses [Flask's views](https://github.com/jawrainey/acr/blob/master/app/views.py) & [models](https://github.com/jawrainey/acr/blob/master/app/models.py), and Jinja2's [templating](https://github.com/jawrainey/acr/tree/master/app/templates) to prevent code duplication across templates. A description of the routes within the website, including non-obvious design choices are detailed below:

- __/__
    - Advertises the project and provides two buttons that link to the participate page. A session variable is saved depending on the button pressed. This saves the `role` of the viewer as either `citizen` or `researcher`, which is used within the participate form to customise the view. If visit the participate page without having been on the home page, then a drop-menu is shown for them to select their role.
- __/participate__
    - Saves the users details, and runs the matchmaking algorithm against the saved user details. This is where the users unique token (that is assigned to each hardware-client and used as the unique token in a conversation) is generated. When a user hovers of the 'example skills' images provided, then the skills is displayed to assist them in thinking of skills they may volunteer to researchers.

![Home page](https://www.dropbox.com/s/pmmo2jzrwqbqftk/home.png?dl=1 "Home page for advertising the project")
![Sign-up](https://www.dropbox.com/s/e4cy8lnjf8j9fc9/participate.png?dl=1 "Participant sign-up form")

## Matchmaking algorithm

[This](https://github.com/jawrainey/acr/blob/master/matchmaking.py) proof-of-concept algorithm pairs un-matched users by role (i.e. citizens to researchers and vice versa) based on overlapping skills; future improvements would utilise [NLTK](http://www.nltk.org/) and rank skills to enable sorting.