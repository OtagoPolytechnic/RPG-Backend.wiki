# Endpoints

## User
### Registration

- **Endpoint:** `/auth/register`
- **Method:** POST
- **Description:** Allow new users to create an account for logging in and connecting characters to their accounts.
- **Example Request:**
 ```json
{
"username": "bobby",
"password": "test"
}
```
- **Example Successful Response:**
```json {
{
    "msg": "User successfully registered",
    "data": {
        "id": 4,
        "username": "bobbyss",
        "role": "BASIC",
        "createdAt": "2023-10-29T02:22:21.163Z"
    }
}

```

### Login

- **Endpoint:** `/auth/login`
- **Method:** POST
- **Description:** User login. Requires the token returned for accessing other features.
- **Example Request:**
 ```json
 {
"username": "bobby",
"password": "test"
}
```

- **Example Successful Response:**
 ```json
{
    "msg": "bobbyss successfully logged in",
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6NCwiaWF0IjoxNjk4NTQ2NTg5LCJleHAiOjE2OTg1NTAxODl9.W0qvv-HEvivYQwrydBzRETnxAipkvNQbrpRE9Or-S_E"
}
```

## Character
### Create Character

- **Endpoint:** `/character/create`
- **Method:** POST
- **Description:** Craft a unique character for a user. Users have the flexibility to create multiple characters.
- **Example Request:**
 ```json
 {
"name": "bob",
"gender": "MALE",
"buildId": 1
}
```
- **Example Successful Response:**
 ```json
 {
    "data": {
        "id": 5,
        "name": "bobey",
        "gender": "MALE",
        "stats": {
            "mana": 1,
            "attack": 6,
            "health": 6,
            "agility": 2,
            "defense": 4
        },
        "buildId": 1,
        "userId": 4,
        "locationId": 1,
        "currency": 100,
        "XP": 0
    }
}
```

### Get All Characters (User Logged In)

- **Endpoint:** `/character`
- **Method:** GET
- **Description:** Returns all characters associated with the user logged in.

### Get Character (User Logged In)

- **Endpoint:** `/character:name`
- **Params:** `:name` is characters name, this is unique
- **Method:** GET
- **Description:** Returns the character with this name, will check it is associated with user logged in.

### Update a characters (Character must belong to logged in user)

- **Endpoint:** `/character/update/:characterId`
- **Method:** PUT
- **Description:** Update fields within a character, allowed fields are as follows (currency, XP, location, stats)
- **Example Request:**
 ```json
{
  "currency": 150,
  "XP": 5
}
```

http://localhost:3000/api/v1/character/update/1

### Add item to characters inventory (Character must belong to logged in user)

- **Endpoint:** `/character/inventory/add`
- **Method:** POST
- **Description:** Add an existing item to a players inventory
- **Example Request:**
 ```json
{
  "characterId": 1,
  "itemId": 1
}
```

### Get the items in a characters inventory (Character must belong to logged in user)

- **Endpoint:** `/character/inventory/:characterId`
- **Method:** GET
- **Description:** Returns all the items in the characters inventory

## Builds
### Browse Builds

- **Endpoint:** `/builds`
- **Method:** GET
- **Description:** Retrieve a comprehensive list of all available character builds accessible to the user.

### Create Builds (Admin)

- **Endpoint:** `/builds/create`
- **Method:** GET
- **Description:** Specifically designed for admin users, this endpoint facilitates the seeding of a foundational set of character builds.

## Items
### Get All Builds
- **Endpoint:** `/items`
- **Method:** GET
- **Description:** Get all items that have been created.

### Create Item

- **Endpoint:** `/items/create`
- **Method:** POST
- **Description:** Create an item which a character can pickup, includes name, type and level.
- **Example Request:**
 ```json
{
  "name": "test",
  "type": "weapon",
  "level": 1
}
```







