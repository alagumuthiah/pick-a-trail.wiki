# Backend Routes:

`Users`

* POST /users/login
* POST /users/signup
* DELETE /users/logout

`Trails`

* GET /trails
* POST /trails - only admin users can add a new trail
* GET /trails/:id
* PUT /trails/:id - only admin users can update existing trail
* DELETE /trails/:id - only admin users can delete a trail

`Parks`

* GET /parks
* POST /parks - only admin users can add a new park
* GET /parks/:id
* PUT /parks/:id - only admin users can update existing trail
* DELETE /parks/:id - only admin users can delete a trail

`Lists`

* GET /lists
* POST /lists - Create a new List
* GET /lists/:id - get a specifc list
* PUT /lists/:id - append the trail ids to the list
* DELETE /lists/:id - delete the specific list with the given id

`CompletedSavedUserTrails`

* GET /CompletedSavedUserTrails&type=queryParams
* POST /CompletedSavedUserTrails&type=queryParams Create an entry if not present and then add the boolean values to saved or completed based on the query parameter
* CHECK ON DELETION / UPDATION
    - Update/ delete scenarios - when saved is removed, completed is removed, Both are added, both are removed.

`Review`

* GET /reviews/:userId - Returns all the reviews by the user
* GET /reviews/:trailId - Returns all the reviews for a specific trail
* GET /reviews/:userId/:trailId
* POST /reviews/:trailId - User has to be loggedin to post a review
* PUT /reviews/:trailId - Only the user created the review can update/delete
* DELETE /reviews/:trailId - Only the user created the review can update/delete

`Activities`

* GET /activities/:userId - Return all activities by the user
* GET /activities/:activityId - List the specific activity
* POST /activities/ - Add an activity
* PUT /activities/:activityId - Only the user created the activity can update
* DELETE /activities/:activityId - Only the user created the activity can delete
* GET /activities/local - List activities based on location
* GET /activities/community - List activities of the user's followers
