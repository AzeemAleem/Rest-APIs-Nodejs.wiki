This API serves as the backbone for our system and provides various endpoints to interact with the data. This guide will help you understand how to use the API effectively.

# Base URL
The base URL for all API endpoints is http://localhost:8080/. Make sure to prepend this URL to each endpoint mentioned in this documentation.

# Endpoints
The following are the main endpoints available in the API:

### /Auth
* PUT /auth/signup: Create a new user.
* POST /auth/login: Login an existing user.

### * /Feed

* GET /feed/posts: Retrieve a list of posts.
* GET /feed/post/{id}: Retrieve a specific post by its ID.
* POST /feed/post: Create a new post.
* PUT /feed/post/{id}: Update an existing post.
* DELETE /feed/posts/{id}: Delete a post.

