```
{
  entities: {
    listing: {
      1: {
        id: 1,
        body: "marioshouse",
        ownerId: 2,
      },
      2: {
        id: 2,
        body: "bowserscastle",
        ownerId: 17,
      },
      5: {
        id: 3,
        body: "toadshut",
        ownerId: 8,
      }
    },
    users: {
      15: {
        id: 3,
        username: "peach123",
      },
      20: {
        id: 2,
        username: "luigi10",
      }
    },
    reviews: {
        1: {
           id: 1, 
           userId: 2, 
           listingsid: 2
        }
    }
  },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
  },
  session: { currentUserId: 5 }
}