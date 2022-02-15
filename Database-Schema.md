![cubeagram db schema](https://user-images.githubusercontent.com/30273596/154101173-092c7181-0e67-4d8c-ae60-5e7c55b1eb89.png)

## Users

| Column Name    | Datatype      | Constraints      |
|----------------|---------------|------------------|
| id             | INTEGER       | PK, NOT NULL     |
| username       | VARCHAR(50)   | NOT NULL, UNIQUE |
| email          | VARCHAR(255)  | NOT NULL, UNIQUE |
| imageUrl       | VARCHAR(255)  | NOT NULL         |
| hashedPassword | VARCHAR       | NOT NULL         |
| createdAt      | TIMESTAMP     | NOT NULL         |
| updatedAt      | TIMESTAMP     | NOT NULL         |


## Posts

| column name | data type    | details       |
|-------------|--------------|---------------|
| id          | INTEGER      | PK, NOT NULL  |
| userId      | INTEGER      | NOT NULL      |
| imageUrl    | VARCHAR(255) | NOT NULL      |
| body        | TEXT         |               |
| createAt    | TIMESTAMP    | NOT NULL      |
| updatedAt   | TIMESTAMP    | NOT NULL      |
* userId references users

## Comments 

| column name | data type | details       |
|-------------|-----------|---------------|
| id          | INTEGER   | PK, NOT NULL  |
| userId      | INTEGER   | NOT NULL      |
| postId      | INTEGER   | NOT NULL      |
| body        | TEXT      | NOT NULL      |
| createAt    | TIMESTAMP | NOT NULL      |
| updatedAt   | TIMESTAMP | NOT NULL      |
* userId references users
* postId references posts

## Likes

| column name | data type | details       |
|-------------|-----------|---------------|
| id          | INTEGER   | PK, NOT NULL  |
| userId      | INTEGER   | NOT NULL      |
| postId      | INTEGER   | NOT NULL      |
| commentId   | INTEGER   | NOT NULL      |
| createAt    | TIMESTAMP | NOT NULL      |
| updatedAt   | TIMESTAMP | NOT NULL      |
* userId references users
* postId references posts
* commentId references comments 

## Followers
| column name | data type | details       |
|-------------|-----------|---------------|
| id          | INTEGER   | PK, NOT NULL  |
| userId      | INTEGER   | NOT NULL      |
| followerId  | INTEGER   | NOT NULL      |
| createAt    | TIMESTAMP | NOT NULL      |
| updatedAt   | TIMESTAMP | NOT NULL      |
* userId references users
* followerId references users 