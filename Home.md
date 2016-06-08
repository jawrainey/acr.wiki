# Overview

> How can technologies enable citizens to have an active role in research?

[ACR](https://github.com/jawrainey/acr/) is an audio based communication system that aims to initiate engagements between older citizens and researchers. It responds to [Newcastle University’s](www.ncl.ac.uk/) and [Open Lab’s](https://openlab.ncl.ac.uk/) civic engagement agenda. Older citizens are matched to researchers based on their skills with the vision that ACR will mediate the initial steps of integrating older citizens and their volunteered skills into a research team. 

Two bespoke artefacts were created to explore this research question and based on previous design workshops undertaken with researchers and participants, which are illustrated below. This Wikipedia outlines the software and hardware for audio conversations to be exchanged between the researcher (book) and citizen (vase):

![Bespoke artefacts created](https://www.dropbox.com/s/jk62evxczxxw3fr/both.jpg?dl=1 "The bespoke artefacts created")

__Software architecture__
   
- [[ Conversation structure | Conversation-structure ]]
- [[ Server codebase | Server-codebase ]]
    - [[ REST API | Server-codebase#rest-api ]]
    - [[ Database design | Server-codebase#database-design ]]
    - [[ Recruiting website | Server-codebase#recruiting-website ]]
    - [[ Matchmaking algorithm | Server-codebase#matchmaking-algorithm ]]
- [[ Client codebase | client-codebase ]]
    - [[ Features | client-codebase#features ]]
      - [[ Record | client-codebase#features#record ]]
      - [[ Play | client-codebase#features#play ]]
      - [[ Next | client-codebase#features#next ]]
      - [[ Previous | client-codebase#features#previous ]]
      - [[ Users | client-codebase#features#users ]]
      - [[ State | client-codebase#features#state ]]

__Hardware architecture__

- [[ Book | book ]]
    - [[ Controls | book#controls ]]
    - [[ Power | book#power ]]
    - [[ Microphone | book#microphone ]]
    - [[ Speakers | book#speakers ]]
    - [[ Notifications | book#notifications ]]
- [[ Vase | vase ]]
    - [[ Controls | vase#controls ]]
    - [[ Power | vase#power ]]
    - [[ Motor control | vase#motor-control ]]
    - [[ Microphone | vase#microphone ]]
    - [[ Speakers | vase#speakers ]]
    - [[ Notifications | vase#notifications ]]