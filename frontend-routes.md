##  frontend routes

Our components are organized thusly:

* ```Root```
    * ```App```
        * ```NavBar```
            * ```Search```
            * ```Account```
        * main component
        * ```Footer```

The proceeding routes, defined in ```App```, will render component between ```NavBar``` and ```Footer```.

* ```/```
    * ```SplashPage```

* ```/login```
    * ```SessionForm```

* ```/signup```
    * ```SessionForm```

* ```/browse```
    * ```FilmIndex```

* ```/browse/filmId```
    * ```FilmShow```

* ```/browse/genre```
    * ```GenreShow```

* ```/browse/queue```
    * ```UserQueue```

* ```/search```
    * ```SearchPage```

* ```/users/``` (BONUS)
    * ```User Profile```
        * ```Thumbs```
