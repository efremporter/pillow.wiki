## HTML
* `GET / StaticPagesController#root`
## API Endpoints
## `users`
* `GET /api/users` - returns the user information as well as the properties liked
* `POST /api/users` - sign up
## `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out
## `properties`
* `GET /api/properties` - returns relevant properties (filtered by `data`/`params`)
* `GET api/properties/:id` - returns property
## `likes`
* `POST /api/likes` - like a property
* `DELETE /api/likes/:id` - unlike a property