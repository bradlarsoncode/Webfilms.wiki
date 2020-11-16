# MVP List

Webfilms is a video streaming service in the style of Netflix.

Avoid responsibilities...escape reality...chill. Webfilms

## 1. Hosting on Heroku (.5 day)

## 2. New account creation, user login/logout (4 days) 
* New Users can sign up, and existing accounts can login, logout
* Users without an account can only access the splash page.
* Demo login allows all functionality of logged in user.   


## 3. All videos index and video show page(1 days)
* Logged in users can view an index page with all videos 
* Selecting the film will take the user to the show page
* Each individual video will have a show page to play the film. 


## 4. Genres(1 day)
* Assign films to a genre
* Hover over video on index page to pop-up the image
* Film's will be displayed by genres
* User can scroll left to right through row of genre sorted films with carousel

## 5. Search (4 days) 
* User can search for films based on genre, title
* Each genre and title have their own search landing page
* Implement debouncing to delay search feature until user has entered more than 3 characters

## 5. Film Modals (3 days) 
* Upon clicking on selected films from index page, film modal will pop up
* Modal will darken items behind it and display film information
* Clicking play will take the user to the film's show page
* Clicking outside the modal will take the user back to the index page

## 7. Production README(1 day)

## 8. Queue(***BONUS)
* User can CREATE a list to add films
* User can add additional films or remove films from the list
* Accessed via queue show paged link in the nav bar
* Bonus: sorting feature (alphabetically, user chosen order, year...)

## 9. User Profile (***BONUS)
* User can change email and/or password
* New Users will be prompted, when creating their account, to select genre preferences, which will sort films with that genre to the top of the films index 
* User can change favorite genres and those genres will be featured at the top of the home index page 
* User's thumb up and thumb downs can be viewed
* Films will be displayed based on preferences, some of which were selected by user when creating account, 
  and others would be added based on films viewed by the user.

