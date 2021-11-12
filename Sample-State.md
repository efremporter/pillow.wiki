{
  entities: {
    users: {
      1: {
        id: 1,
        username: "joe_smith",
        email: "joesmith17@gmail.com",
      },
      2: {
        id: 2,
        username: "carol_wang",
        email: "wang_carol1988@hotmail.com",
      }
    },
    properties: {
      11: {
        id: 1,
        name: "The Mission Apartments",
        address: "363 Mission Street, San Francisco, CA 94111"       
      },
      23: {
        id: 2,
        name: "Warren Condos"
        address: "1894 Cardone Way, San Pablo, CA 94362"
      }
    },
    likes: {
        1: {
           id: 1, 
           userId: 2,
           propId: 11
        }
    }
  },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"]
  },
  session: { currentUserId: 11 }
}