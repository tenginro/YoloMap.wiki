# Database Schema
![Screenshot 2023-04-18 at 12 06 45](https://user-images.githubusercontent.com/108156588/232837198-7837883f-23a0-4a17-bff4-cc8462a116ab.png)


# Backend Routes

## Users

### GET /api/users/
* Returns the information for all users

### GET /api/users/:id
* Returns the information for one user

## Sessions

### GET /api/auth/
* Returns the information for the logged-in user

### POST /api/auth/signup
* Signs a new user up

### POST /api/auth/login
* Logs in a user

### DELETE /api/auth/
* Logs out a user

## Business Place

### GET /api/places/
* Returns the information for all places

### POST /api/places/
* Creates a new business

### GET /api/places/:id
* Returns the information for one place

### DELETE /api/places/:id
* Deletes a places

## Products

### GET /api/products/
* Returns the information for all products

### POST /api/products/
* Creates a new product

### GET /api/products/:id
* Returns the information for one product

### DELETE /api/products/:id
* Deletes a product