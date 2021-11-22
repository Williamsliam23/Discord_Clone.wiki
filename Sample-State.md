```
{ 
  entities: {
      users: {
           1: {
              id: 1,
              email: "13trials@gmail.com",
              username: "Heracles"
           },
           2: {
              id: 2,
              email: "badankle@gmail.com",
              username: "Achilles"
           },
           3: {
              id: 3,
              email: "igotwalls@gmail.com",
              username: "Priam"
           }
        },
      servers: {
             1: {
                id: 1,
                name: "Troy",
                owner_id: 3
             },
             2: {
                id: 2,
                name: "Myrmadons",
                ownerId: 2
             },
             3: {
                id: 3,
                name: "Greece",
                ownerId: 1
             },
       },
     channels: {
               1: {
                  id: 1,
                  name: "Trojan Wall",
                  serverId: 1
               },
               2: {
                  id: 2,
                  name: "Greek army",
                  serverId: 1
               },
               3: {
                  id: 3,
                  name: "Nemean Lion",
                  severId: 3
               }
        },
     messages: {
               1: {
                  id: 1,
                  body: "I will fight bare handed",
                  authorId: 1,
                  channelId: 3
               },
               2: {
                  id: 2,
                  body: "Our walls are impenetrable",
                  authorId: 2,
                  channelId: 1
               },
               3: {
                  id: 3,
                  body: "I'm already inside",
                  authorId: 2,
                  channelId: 1
               },
               4: {
                  id: 4,
                  body: "?",
                  authorId: 3,
                  channelId: 1
               }
        },
     Joins: {
            1: {
                id: 1,
                userId: 1,
                serverId: 3
            },

            2: {
                id: 2,
                userId: 2,
                serverId: 1
            },
            3: {
                id: 3,
                userId: 3,
                serverId: 1
            },
            4: {
                id: 4,
                userId: 2,
                serverId: 2
            }
    },
  ui: {
    loading: true/false,
  },
  session: {
    currentUserId: 1,
  },
  errors: {
    login: ["Invalid email/username or password"],
    register: ["That email is already registered", "Please use a password with the requirements", "That username is unavailable"]
  }
}
```