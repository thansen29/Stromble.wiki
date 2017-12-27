```
# Frontend Routes

/login - display log in form
/signup - display sign up form
/dashboard - user's home page
/workouts/new - create workouts
/workouts/show 
/workouts - view your workouts (page to display all workouts cleanly in a table)
/routes/new - create routes
/routes - view routes
/routes/show - show page for the route

# API Endpoints

## Users
GET /api/users/new - login page (new)
POST /api/users - create user (create)
GET /api/users/:id - show/profile page (show)

## Workouts
GET /api/workouts - gets all workouts for a user (index)
GET /api/workouts/new - display form to create new workout (new)
GET /api/workouts/:id - shows the specific workout (show)
POST /api/workouts - creates a new workout (create)
PATCH /api/workouts/:id - edits a workout (update)
DELETE /api/workouts/:id - deletes a workout (destroy)

## Routes
GET /api/routes - gets all routes for a user (index)
GET /api/routes/new - display page to create new route (new)
GET /api/routes/:id - shows the specific route (show)
POST /api/routes - creates a new route (create)
DELETE /api/routes/:id - deletes a route (destroy)