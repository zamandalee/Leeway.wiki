## Frontend Routes
Components organized as follows:
- ```Root```
  - ```App```
    - ```NavBar```
    - main component
    - ```Footer```

The following routes, defined in ```App```, will render components between ```NavBar``` and ```Footer```:
- ```/```
  - ```Splash```
- ```/login```
  - ```SessionForm```
- ```/signup```
  - ```SessionForm```
- ```/workspace```
  - ```#general channel```, with ```ChannelIndex``` and ```DirectMessageIndex``` in sidebar
- ```/channels/new```
  - ```ChannelForm``` and ```ChannelIndex```
- ```/channels/:id```
  - channel show page, with ```ChannelIndex``` and ```DirectMessageIndex``` in sidebar
- ```/directmessages/new```
  - ```DirectMessageForm``` and UsersIndex
- ```/directmessages/:id```
  - directmessages show page, with ```ChannelIndex``` and ```DirectMessageIndex``` in sidebar