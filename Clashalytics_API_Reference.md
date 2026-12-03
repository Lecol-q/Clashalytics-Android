This is the documentation for Clashalytics REST APIs. These are endpoints used to retrieve data without exposing the hidden arcitecture of the software. 

Below you can find the controller classes for each endpoint. This documentation will only show the class and its endpoint without exposing the underlying components.

# UsersController.java
*UserController uses the `@RestController` annotation. It is a combination of `@Controller` & `@ResponseBody`*

## `/register` 

This endpoint will call on 
`public ResponseEntity<Void> createNewUser(@RequestBody AuthRequest authRequest)`

Description: Creates a new user account using the supplied username and password. The endpoint checks for existing username, and if the username supplied already exist, it will return a `409` response

| Property                | Value              |
| ----------------------- | ------------------ |
| Method                  | `POST`             |
| Endpoint                | `/register`        |
| Content-Type            | `applicaiton/json` |
| Authentication required | No                 |




## `/login`

This endpoint will call on
`public ResponseEntity<UserResponse> loginUser(@RequestBody AuthRequest authRequest, HttpServletRequest, HttpServletResponse response`

Description: Authenticates an existing user using their username and password. If authentication succeeds, the server establishes and authenticated session and returns the user's account information

| Property                | Value              |
| ----------------------- | ------------------ |
| Method                  | `POST`             |
| Endpoint                | `/login`           |
| Content-Type            | `application/json` |
| Authentication Required | No                 |

## `/me`

This endpoint will call on
`public ResponseEntity<UserResponse> persistLogin()`

Description: This endpoint is used to persist a login. It attempts to get an authentication. If there is an authentication then it will return a response of `ok`, if not the endpoint will return a `401` conflict

# PlayerController.java
*PlayerController uses the `@RestController` annotation. It is a combination of `@Controller` & `@ResponseBody`*

## `/stats`
This endpoint will call on `public Player getPlayer(@RequestParam String tag`
Description: Returns the information of the player using the `tag`

## `/topthree`
This endpoint will call on `public Leaderboard getTopThree()`
Description: Returns the top three players on request

## Endpoint: `/global-leaderboard`
This endpoint will call on `public Leaderboard getTopGlobalPlayers()`
Description: Returns the top 100 players on request

# SavedPlayerController.java
*SavedPlayerController uses the `@RestController` annotation. It is a combination of `@Controller` & `@ResponseBody`*

## `/save-player`
This endpoint will call on 
`public ResponseEntity<Void> savedPlayer(@RequestParam String tag)` 

Description: Will save the player based off the `tag` parameter to a user account.
If attempting to save a player that already exists, it will return a `409` response

## `/remove-player`
This endpoint will call on
`public ResponseEntity<Void> deletePlayer(@RequestParam String tag)`

Description: This will remove a player from a user account

## `/retrieve-saved-player`
This endpoint will call on
`public List<SavedPlayer> getSavedPlayers()`

Description: This will return a list of saved players based on a user account