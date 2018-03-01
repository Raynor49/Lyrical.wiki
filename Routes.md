# Frontend Routes
* /login
* /signup
* /tracks/new
* /tracks  - track list & homepage?
* /tracks/:trackId
* /annotation/:annotationId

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
* **GET** /api/tracks/:id/annotations/:id
* **POST** /api/tracks/:id
* **PATCH** /api/tracks/:id/annotations/:id
* **DELETE** /api/tracks/:id/annotations/:id

## Comments
* **GET** /api/tracks/:id/comments/:id
* **POST** /api/tracks/:id
* **PATCH** /api/tracks/:id/comments/:id
* **DELETE** /api/tracks/:id/comments/:id

## Upvotes
* ** **POST** /api/tracks/:id/annotations/:id
* ** **DELETE** /api/tracks/:id/annotations/:id