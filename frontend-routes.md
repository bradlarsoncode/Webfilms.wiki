##  frontend routes

Our components are organized thusly:

* ```Root```
    * ```App```
        * ```NavBar```
            * ```Queue```
            * ```Search```
            * ```Account```
        * main component
        * ```Footer```

The proceeding routes, defined in ```App```, will render component between ```NavBar``` and ```Footer```.

* ```/```
    * ```Splash(FilmIndex)```

* ```/login```
    * ```SessionForm```

* ```/signup```
    * ```SessionForm```

* ```/users/:userId```
    * ```User Profile```
        * ```Thumbs```

* ```/browse/filmId```
    * ```FilmShow```

* ```/browse/genreId```
    * ```GenreShow```

* ```/browse/queue```
    * ```UserQueue```

* ```/search```
    * ```SearchPage```
