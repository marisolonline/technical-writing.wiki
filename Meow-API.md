The Meow API allows developers to create and customize cat avatars to be displayed on websites.

# Getting Started
The Meow developer platform is an open-source project that gives you access to the Meow API with simple REST commands. To begin, clone the central Meow project to a local repository.
```
git clone ssh://sally@meowapi.com/path/to/my-meow-avatar.git
cd my-meow-avatar
# You have a local copy of Meow API
```

# Meow API Commands
Now that you have initiated your own local copy of Meow API, use any of the commands below to customize your avatar:

## Retrieve all cats [GET]
Lists all cats in the database
```
GET /cats
```
<details>
<summary><b>Parameters</b></summary>
NONE
</details>

<details>
<summary><b>Responses</b></summary>

| http code | content-type | response |
| --------- | ------------ | -------- |
| 201       | text/plain;charset=UTF-8 | {{"code":"201","message":"Cats retrieved successfully"}, {"cats": {{"cat_id": 5, "cat_type": "persian", "cat_name": "Mr. Whiskers", "cat_color": "white", "cat_age": "5", "cat_gender": "male"},{"cat_id": 7,"cat_type": "siberian", "cat_name": "Fluffy", "cat_color": "gray", "cat_age": "8", "cat_gender": "female"}}}} |
</details>

## Delete a cat [DELETE]
Deletes a specific cat based on its ID
```
DELETE /cats/{cat_id}
```
<details>
<summary><b>Parameters</b></summary>

| name   | data_type | requirement | description                               |
| ------ | --------- | ----------- | ----------------------------------------- |
| cat_id | num       | required    | Specific ID to singular entry in database |
</details>

<details>
<summary><b>Responses</b></summary>

| http code | content-type | response |
| --------- | ------------ | -------- |
| 201       | text/plain;charset=UTF-8 | {"code":"201","message":"Cat deleted successfully"} |
| 400       | application/json | {"code":"400","message":"Bad Request"} |
| 404       | text/html;charset=utf-8 | {"code":"404","message":"Cat Not Found"} |
</details>

## Create new cat [POST]
Creates a new cat with specific attributes
```
POST /cats
```
<details>
<summary><b>Parameters</b></summary>

| name   | data_type | requirement | description                               |
| ------ | --------- | ----------- | ----------------------------------------- |
| cat_type | string  | required    | cat's breed |
| cat_name | string | optional | cat's name |
| cat_color | string | required    | cat's color |
| cat_age | num | required | cat's age |
| cat_gender | string | optional | cat's gender |
</details>

<details>
<summary><b>Responses</b></summary>

| http code | content-type | response |
| --------- | ------------ | -------- |
| 201       | text/plain;charset=UTF-8 | {"code":"201","message":"Cat created successfully", cats: {"cat_id": 5, "cat_type": "awesome", "cat_name": "Mr. Whiskers", "cat_color": "black", "cat_age": "5", "cat_gender": "male"}} |
| 400       | application/json | {"code":"400","message":"Bad Request"} |
| 404       | text/html;charset=utf-8 | {"code":"404","message":"Cat Not Found"} |
</details>

## Update cat details [PUT]
Updates attributes of a specific cat
```
PUT /cats/{cat_id}
```
<details>
<summary><b>Parameters</b></summary>

| name   | data_type | requirement | description                               |
| ------ | --------- | ----------- | ----------------------------------------- |
| cat_type | string  | required    | cat's breed |
| cat_name | string | optional | cat's name |
| cat_color | string | required    | cat's color |
| cat_age | num | required | cat's age |
| cat_gender | string | optional | cat's gender |
</details>

<details>
<summary><b>Responses</b></summary>

| http code | content-type | response |
| --------- | ------------ | -------- |
| 201       | text/plain;charset=UTF-8 | {"code":"201","message":"Cat updated successfully", cats: {"cat_id": 5, "cat_type": "awesome", "cat_name": "Mr. Bond", "cat_color": "black", "cat_age": "5", "cat_gender": "male"}} |
| 400       | application/json | {"code":"400","message":"Bad Request"} |
| 404       | text/html;charset=utf-8 | {"code":"404","message":"Cat Not Found"} |
</details>

# How to use cat avatars
To use a specific cat avatar, run the following in a command prompt:
```
fakeProcessor encode cat {cat_id}
```

This will save an encoded image to your local copy of the Meow API, and can be used online.