# API Documentation

ZipCamp's API is organized around ReST. Our API has predictable resource-oriented URLs, accepts JSON-encoded request bodies, returns JSON-encoded responses, and uses standard HTTP response codes and verbs.

These API routes are not user-facing and should only be used by developers.

## Session Routes

#### `GET /api/auth`

Returns the user object if the user ID stored in the session is valid. Otherwise, it returns a 401 with a message of "Unauthorized."

#### `POST /api/auth/login`

Returns the user object if the user provided credentials that match a user in the database.

#### `GET /api/auth/logout`

Returns a message of `"User logged out"` on successful logout.

#### `POST /api/auth/signup`

Returns the new user object if the user provided all the required information to create a new user account.

## Spot Routes

#### `GET /api/spots`

Returns either the first 20 Spots or the 20 Spots on the page specified in the query string.

Possible query parameters are:

* `region`
* `state`
* 'avgRating'

#### `POST /api/spots`

Returns the newly created spot object if the form was successfully validated.

#### `GET /api/spots/<int:spot_id>`

Returns the single spot.

#### `PUT /api/spots/<int:spot_id>`

Returns the updated spot if the form was successfully validated.

#### `DELETE /api/spots/<int:spot_id>`

Returns the first 20 spots if the specified spot was successfully deleted.

#### `DELETE /api/spot_images/<int:spot_images_id>`

Returns the updated spot if the image was successfully removed from the database.

## Tips Routes

#### `POST /api/spots/<int:spot_id>/tips`

Returns the updated spot object that contains the new tip if the tip passed validation.

#### `PUT /api/tips/<int:tip_id>`

Returns the updated spot object that contains the updated tip if the tip passed validation.

#### `DELETE /api/tips/<int:tip_id>`

Returns the updated spot object that contained the old tip if the tip was successfully deleted.

## Search Routes

#### `GET /api/search`

Returns the first 10 spots whose blurbs, directions, state, region, adventures, or tips contain a match for the search query in the query string.

Possible query parameters are:

* `blurb`
* `directions`
* `state`
* `region`
* `adventure`
* `tip`

---

# Bonus Routes
