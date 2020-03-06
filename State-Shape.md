```javascript
{

  entities: {

          movies: {
                1: {
                  id: 1
                  title: "Godfather",
                  description: "The Godfather "Don" Vito Corleone is the head of the Corleone mafia family in New York."
                  awsConnect: "url/godfather",
                  imageUrl: "file/godfather_img",
                  userId: [16]          
                  },
                2: {
                  id: 2
                  title: "Godfather II",
                  description: "The life of Vito Corleone is shown as he becomes from a boy born in Sicily to one of the most respected mafia dons of New York while Micheal attempts to expand his business empire into Las Vegas."
                  awsConnect: "url/godfatherII"
                  imageUrl: "file/godfather2_img"  
                  },
                3: {
                  id: 3
                  title: "Braveheart",
                  description: "Braveheart is a 1995 American epic war film directed and co-produced by Mel Gibson, who portrays William Wallace, a late-13th-century Scottish warrior."
                  awsConnect: "url/braveheart"
                  imageUrl: "file/braveheart_img" 
                  }
               },

          users: {
               16: {
                  id: 16,
                  first_name: Rodrigo,
                  lastname: Barbosa,
                  email: rodrigo91@gmail.com,
                  userMovies: [2,3]
                  },
                22: {
                  id: 22,
                  first_name: Gerry,
                  lastname: Anderson,
                  email: citrus_love@gmail.com,
                  userMovies: null
                  },
                32: {
                  id: 32,
                  first_name: Joe,
                  lastname: Fransesco,
                  email: ballpark_joe@gmail.com,
                  userMovies: [1]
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
          errors: {
                 login: ["Incorrect username/password combination"],
                  },
          session: { currentUserId: 22 }
    }
}
```