# Backend Routes

## HTML
* ``` GET/ StaticPagesController#root```

## API Endpoints

## ```users```
* ```POST /api/users``` - Sign up

### ```session```
* ```POST /api/session``` - Login
* ```DELETE /api/session``` - Logout

### ```films```
* ```GET /api/films``` - Return all films
* ```GET /api/films/:id``` - Returns a film

### ```genres```
* ```GET /api/genres``` - Return all genres
* ```GET /api/genres/:id``` - Returns a genre

### ```queue```
* ```GET /api/queue``` - Returns film queue