# Database Schema 

![Capstone initial  (1)](https://github.com/rrod11/animenation/assets/138027440/5d648f9c-5dfd-4332-bba9-475850c9790c)

#  Backend Routes

## Users 

###  `GET /api/users/`

* Returns the information for all users 

### `GET /api/users/:id`

* Returns the information for the specified user

## Sessions

### `GET /api/auth/`

* Returns the information for the logged in user 

### `POST /api/auth/signup/`

* Signs up a new user 


### `POST /api/auth/login`

* Logs in a user


### `DELETE /api/auth/`

* Logs out a user

## Anime Blogs

### `GET /api/anime/`

* Returns the information for all anime posts

### `POST /api/anime/`

* Creates a new anime post

### `GET /api/anime/:id`

* Returns the information for a specific anime

### `DELETE /api/anime/:id`

Deletes the specified anime post

## Reviews 

### `GET /api/review/`

* Returns all reviews

### `GET /api/review/:id`

* Returns a review

### `POST /api/review/new`

* Creates a review

### `PUT /api/review/:id`

* Edits a review

### `DELETE /api/review/:id`

Deletes a review

## Images

### `POST /api/images/`

* Creates a new image

### `DELETE /api/images/:id`

* Deletes an image
