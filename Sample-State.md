```
{
entities: {
  movies: {
     1:  {
    	id: 1,
	title: “Pixel Perfect”,
        description: “A woman seeks out the man of her dreams. The catch? All she has is a picture she found on the internet.”,
        rating: “PG-13”,
        year: 2018,
        videoUrl: “videourl.mp4”,
        imageUrl: “poster.jpg”
     },
     2:  {
    	id: 6,
	title: “Murder Cat”,
        description: “All cats want to murder people… Murder Cat actually does.”,
        rating: “G”,
        year: 2020,
        videoUrl: “videourl.mp4”,
        imageUrl: “poster.jpg”
     }
  },

    queue: {
     3:  {
  	id: 2,
	user_id: 67,
	title: “Silent Film: The Musical!”,
	movie_id: 33
     },
     9: {
      	id: 8,
	user_id: 3,
	Title: “Revenge of the Software Enginerds”,
	movie_id: 12
    	 }
     },

      genres: {
     12:  {
    	id: 1,
	title: “Scandanavian Neo-Romance”,
     },
     2:  {
    	id: 34,
	title: “Forgettable Films”,
     }
   },

   ui: {
  	loading: true/false
    },
   errors: {
	login: [“Incorrect email or password”],
	signup: [“email already exists”],
	search: [“title not found”]
    }
   session: {
        currentUserId: 3
   }
}

