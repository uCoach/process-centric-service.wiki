The Process Centric Service is where the logic between different business services is implemented. In this service are implemented different procedures:

* 1. User Registration
 ** a. Register new user [through business logic]
 ** b. Login the user through [through authentication-api] and request a new token
 ** c. Send a welcome tweet
 ** d. Return the token to the client

* 2. Register new Health Measure
 ** a. Register a new measure [through business logic]
 ** b. Start a goal-check procedure [through business logic]
 ** c. If some goal has been achieved, send a congratulation tweet [through twitter api]
 ** c. Return a funny message [through external api] to show to the user


