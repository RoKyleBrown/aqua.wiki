```javascript
{

  entities: {

          movies: {
                1: {
                  id: 1
                  title: "Godfather",
                  description: "The Godfather "Don" Vito Corleone is the head of the Corleone mafia family in New York."
                  aws_connect: "url/godfather"
                  image_url: "url/godfather_img"          
                  },
                2: {
                  id: 2
                  title: "Godfather II",
                  description: "The life of Vito Corleone is shown as he becomes from a boy born in Sicily to one of the most respected mafia dons of New York while Micheal attempts to expand his business empire into Las Vegas."
                  aws_connect: "url/godfatherII"
                  image_url: "url/godfather2_img"  
                  },
                3: {
                  id: 3
                  title: "Braveheart",
                  description: "Braveheart is a 1995 American epic war film directed and co-produced by Mel Gibson, who portrays William Wallace, a late-13th-century Scottish warrior."
                  aws_connect: "url/braveheart"
                  image_url: "url/braveheart_img" 
                  }
               },

          users: {
               16: {
                  id: 16,
                  email: rodrigo91@gmail.com,
                  user_movies: [2,3]
                  },
                2: {
                  id: 22,
                  email: citrus_love@gmail.com,
                  user_movies: null
                  },
                3: {
                  id: 32,
                  email: ballpark_joe@gmail.com,
                  user_movies: [1]
                  }
            },

          genres: {
               1: {
                  id: 1,
                  type: "comedy"  
                  },
                2: {
                  id: 2,
                  type: "drama"
                  },
                3: {
                  id: 3,
                  type: "action-adventure"
                  }
            },
          ui: {
                  loading: true/false
              },
    }
}
```