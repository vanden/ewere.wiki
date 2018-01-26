# Rough first draft of routes

## Frontend Routes
* `/login`
* `/signup`
* `/projects/new` - create a project
* `/project/:projectId` - show a project
* `/project/:projectId/edit` - update a project
* `/teams/new` - create a team
* `/team/:teamId` - show a team
* `/team/:teamId/edit` - update a team
* `/tasks/new` - create a task
* `/task/:taskId` - show a task
* `/task/:taskId/edit` - update a task
* `/users/:userId` - user profile

## API Endpoints
(I am not really sure of how I would use api end points for this app at this point. So, really drafty material, here.)
## users
* `GET /api/users` - returns the user information for the User Search feature
* `POST /api/users` - sign up
## projects
* `GET /api/projects` - returns relevant projects (filtered by data/params)
* `GET /api/projects/:id` - returns project
* `POST /api/projects` - create a project
* `PATCH /api/projects/:id` - edit a project
* `DELETE /api/projects/:id` - delete a project
## tasks
* `GET /api/tasks` - returns relevant tasks (filtered by data/params)
* `POST /api/tasks` - create a task
* `PATCH /api/tasks/:id` - edit a task
* `DELETE /api/tasks/:id` - delete a task
## teams
* `GET /api/teams` - returns relevant teams (filtered by data/params)
* `GET /api/teams/:id` - returns team
* `POST /api/teams` - creates a team
* `PATCH /api/teams/:id` - edit a team
* `DELETE /api/teams/:id` - remove a team
