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
        "id": 1,
        "username": "bobby",
        "role": "BASIC",
        "createdAt": "2023-10-29T23:34:21.059Z"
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
    "msg": "bobby successfully logged in",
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
        "id": 1,
        "name": "bob",
        "gender": "MALE",
        "stats": {
            "mana": 1,
            "attack": 6,
            "health": 6,
            "agility": 2,
            "defense": 4
        },
        "buildId": 1,
        "userId": 3,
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
- **Example Successful Response:**
 ```json
{
    "data": [
        {
            "id": 1,
            "name": "bob",
            "gender": "MALE",
            "stats": {
                "mana": 1,
                "attack": 6,
                "health": 6,
                "agility": 2,
                "defense": 4
            },
            "buildId": 1,
            "userId": 3,
            "locationId": 1,
            "currency": 100,
            "XP": 0,
            "build": {
                "id": 1,
                "title": "Fighter",
                "description": "The Fighter class is a skilled and fearless warrior, specializing in close combat and protecting allies with their strength and martial abilities.",
                "stats": {
                    "mana": 1,
                    "attack": 6,
                    "health": 6,
                    "agility": 2,
                    "defense": 4
                }
            }
        }
    ]
}
```

### Get Character (User Logged In)

- **Endpoint:** `/character/:name`
- **Params:** `:name` is characters name, this is unique
- **Method:** GET
- **Description:** Returns the character with this name, will check it is associated with user logged in.
- **Example Successful Response:**
 ```json
{
    "data": {
        "id": 1,
        "name": "bob",
        "gender": "MALE",
        "stats": {
            "mana": 1,
            "attack": 6,
            "health": 6,
            "agility": 2,
            "defense": 4
        },
        "buildId": 1,
        "userId": 3,
        "locationId": 1,
        "currency": 100,
        "XP": 0,
        "build": {
            "id": 1,
            "title": "Fighter",
            "description": "The Fighter class is a skilled and fearless warrior, specializing in close combat and protecting allies with their strength and martial abilities.",
            "stats": {
                "mana": 1,
                "attack": 6,
                "health": 6,
                "agility": 2,
                "defense": 4
            }
        }
    }
}
```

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
- **Example Successful Response:**
 ```json
 {
    "msg": "bob has been successfully updated",
    "data": {
        "id": 1,
        "name": "bob",
        "gender": "MALE",
        "stats": {
            "mana": 1,
            "attack": 6,
            "health": 6,
            "agility": 2,
            "defense": 4
        },
        "buildId": 1,
        "userId": 3,
        "locationId": 1,
        "currency": 150,
        "XP": 5
    }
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
- **Example Successful Response:**
 ```json
{
    "data": {
        "id": 1,
        "itemId": 1,
        "characterId": 1
    },
    "updatedCharacter": {
        "id": 1,
        "name": "bob",
        "gender": "MALE",
        "stats": {
            "mana": 1,
            "attack": 6,
            "health": 6,
            "agility": 2,
            "defense": 4
        },
        "buildId": 1,
        "userId": 3,
        "locationId": 1,
        "currency": 140,
        "XP": 5
    },
    "message": "Item added"
}
```

### Get the items in a characters inventory (Character must belong to logged in user)

- **Endpoint:** `/character/inventory/:characterId`
- **Method:** GET
- **Description:** Returns all the items in the characters inventory
- **Example Successful Response:**
 ```json
{
    "data": [
        {
            "item": {
                "id": 1,
                "name": "Markos' Sword",
                "type": "Weapon",
                "level": 1,
                "rarity": "Common",
                "buyCost": 10,
                "sellPrice": 5
            }
        },
        {
            "item": {
                "id": 2,
                "name": "Dani's Concentration Potion",
                "type": "Potion",
                "level": 1,
                "rarity": "Uncommon",
                "buyCost": 10,
                "sellPrice": 5
            }
        },
        {
            "item": {
                "id": 3,
                "name": "Jake's Shield",
                "type": "Shield",
                "level": 1,
                "rarity": "Rare",
                "buyCost": 10,
                "sellPrice": 5
            }
        }
    ]
}
```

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

## Merchant
### Sell Item
- **Endpoint:** `/merchant`
- **Method:** POST
- **Description:** Sell an item to the merchant for its sell price. Must be in location 3.
- **Example Request:**
 ```json
{
 "characterId": 1,
 "itemId": 1
}
```
- **Example Successful Response:**
 ```json
{
  "msg": "Item successfully sold, your new balance is 165"
}
```








