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
  - ```#general channel```
- ```/channels```
  - ```ChannelForm``` and ```ChannelIndex```
- ```/channels/:id```
  - channel show page
- ```/directmessages/new```
  - ```DirectMessageForm```
- ```/directmessages/:id```
  - directmessages show page