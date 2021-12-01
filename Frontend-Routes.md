# Frontend Routes

### `/login`
### Log in page
This page displays a log in form
* `GET /login`
* `POST /login`

### `/signup`
### Sign up page
This page displays a signup form.
* `GET /signup`
* `POST /signup`

### `/`
### Home page
This page displays user's notebooks, as well as a navigation bar with login/signup buttons. 
* `GET /`
* `GET /notebooks/new`

### `/notebooks/new`
### Notebook creation page
This page displays a form with which a logged in user can create a new notebook, as well as a navigation bar with login/signup or logout buttons.
* `POST /notebook`

### `/notebook/:notesId`
### Notebook Notes page
This page displays individual note with associated notebook, as well as a navigation bar with login/signup or logout buttons. If the logged in user owns the note, this page also displays an update and delete button. The logged in owners of those notes can update or delete them.
* `GET /notebook/:id`
* `POST /notebook/:id/notes`
* `DELETE /notebook/:id/notes`
* `POST /notebook/:id/notes/:id/`
* `DELETE /questions/:id/answers/:id`



