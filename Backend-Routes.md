## HTML
- GET / StaticPagesController#root

## API Endpoints
### ```users```
- ```GET /api/users``` - returns the user information
- ```POST /api/users``` - sign up
### ```session```
- ```POST /api/session``` - log in
- ```DELETE /api/session``` - log out
### ```channels```
- ```GET /api/channels/:id``` - returns specified channel and associated messages
- ```GET /api/channels``` - returns index of all channels
- ```POST /api/channels``` - returns form to create new channel
- ```PATCH /api/channels/:id``` - returns form to edit existing channel
- ```DELETE /api/channels/:id``` - deletes existing channel
### ```direct_messages```
- ```GET /api/direct_messages/:id``` - returns specified direct message chat and associated messages
- ```POST /api/direct_messages``` - returns form to create new direct message chat
### ```messages```
- ```POST /api/messages``` - creates and sends message to a chat