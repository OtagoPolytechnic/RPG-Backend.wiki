# Endpoints

## User
### Registration

- **Endpoint:** `/auth/register`
- **Method:** POST
- **Description:** Allow new users to create an account for logging in and connecting characters to their accounts.
- **Example Request:**
 ```json
{
"username": "bob",
"password": "test"
}
```

### Login

- **Endpoint:** `/auth/login`
- **Method:** POST
- **Description:** User login. Requires the token returned for accessing other features.
- **Example Request:**
 ```json
 {
"username": "bob",
"password": "test"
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

### Get All Characters (User Logged In)

- **Endpoint:** `/character`
- **Method:** GET
- **Description:** Returns all characters associated with the user logged in.

### Get Character (User Logged In)

- **Endpoint:** `/character:name`
- **Params:** `:name` is characters name, this is unique
- **Method:** GET
- **Description:** Returns the character with this name, will check it is associated with user logged in.

## Builds
### Browse Builds

- **Endpoint:** `/builds`
- **Method:** GET
- **Description:** Retrieve a comprehensive list of all available character builds accessible to the user.

### Create Builds (Admin)

- **Endpoint:** `/builds/create`
- **Method:** GET
- **Description:** Specifically designed for admin users, this endpoint facilitates the seeding of a foundational set of character builds.
