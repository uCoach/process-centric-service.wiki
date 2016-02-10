====New User
Register a new user, log him in to request a token, send a welcome tweet and returns the token to the client
* Path: POST /process/register
* Accepts: application/json
* Produces: application/json
* Requires Authorization: Yes
* Body:
   {
    "firstname": {first name},
    "lastname": {last name},
    "email": {email},
    "birthdate": {birthday format yyyy-mm-dd},
    "password": {password already encrypted},
    "twitterUsername": {twitter username without @}
   }

*Response:
  {
    "token": "e79fdc58f3d1c48f8759bc5ecd258ce822130723df186207fb5833f516fae6be",
    "status": 200
  }