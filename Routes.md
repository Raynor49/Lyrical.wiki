# Frontend Routes
* /login
* /signup
* /tracks/new
* /tracks  - track list & homepage?
* /tracks/:trackId

# Backend Routes
## Users
* **POST**  /api/users

## Tracks
* **GET** /api/tracks
* **POST** /api/tracks
* **PATCH** /api/tracks/:id
* **DELETE** /api/tracks/:id
* **GET** /api/tracks/:id

## Annotations
* **GET** /api/annotations/:id
* **POST** /api/tracks/:id
* **PATCH** /api/annotations/:id
* **DELETE** /api/annotations/:id

## Comments
* **GET** /api/comments/:id
* **GET** /api/annotations/:id
* **POST** /api/tracks/:id
* **POST** /api/annotations/:id
* **PATCH** /api/comments/:id
* **PATCH** /api/annotations/:id
* **DELETE** /api/comments/:id
* **DELETE** /api/annotations/:id

## Upvotes
* ** **POST** /api/tracks/:id/annotations/:id
* ** **DELETE** /api/tracks/:id/annotations/:id