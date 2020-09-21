# MVP List

Webfilms is a video streaming service in the style of Netflix.

Avoid responsibilities...escape reality...chill. Webfilms

## 1. Hosting on Heroku (.5 day)

## 2. New account creation, user login/logout (2 days) 
* New Users can sign up, and existing accounts can login, logout
* Users without an account can only access the splash page.
* Demo login allows all functionality of logged in user.   


## 3. All videos index and video show page(2 days)
* Logged in and and unlogged in users can view an index page with all videos 
* Each individual video will have a show page that displays details about the film, as well as buttons to 
  "play", "add to queue", and thumb up and thumb down(bonus feature). 
* Hover over video on index page to pop-up the image with a description about the film 
* Film's will be display by genres. 
* A Logged in User can thumb up or thumb down a film.(***BONUS)  

## 4. Genres(1 day)
* Assign films to a genres
* A film will have multiple genres and genres will have multiple films

## 5. Search (2 days) 
* User can search for films based on genre, title
* Each genre and title have their own search landing page
* Implement an autocomplete search feature that incorporates debouncing to allow for autosuggestion search box that reduces the API calls to the server(***BONUS) 

## 6. Queue(2 days)
* User can CREATE a list to add films
* User can add additional films or remove films from the list
* Accessed via queue show paged link in the nav bar
* Bonus: sorting feature (alphabetically, user chosen order, year...)

## 7. Production README(1 day)

## 8. User Profile (***BONUS)
* User can change email and/or password
* New Users will be prompted, when creating their account, to select genre preferences, which will sort films with that genre to the top of the films index 
* User can change favorite genres and those genres will be featured at the top of the home index page 
* User's thumb up and thumb downs can be viewed
* Films will be displayed based on preferences, some of which were selected by user when creating account, 
  and others would be added based on films viewed by the user.

