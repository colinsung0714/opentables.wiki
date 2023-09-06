# Database Schema and Backend Routes

## Database Schema

![image](https://github.com/colinsung0714/opentables/assets/99006739/9ec35ea3-197b-4ac3-ab44-6bfd24ae64d8)


# Backend Routes

### Users
GET /api/users/

* Returns the information for all users

GET /api/users/:id

* Returns the information for one user
### Sessions

GET /api/auth/

* Returns the information for the logged in user

POST /api/auth/signup

* Signs a new user up

POST /api/auth/login

* Logs in a user

DELETE /api/auth/

* Logs out a user

