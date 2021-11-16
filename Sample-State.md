```
{ 
  entities: {
      users: {
           1: {
              id: 1,
              email: "13trials@gmail.com",
              username: "Heracles",
           },
           2: {
              id: 2,
              email: "badankle@gmail.com",
              username: "Achilles",
           },
           3: {
              id: 3,
              email: "igotwalls@gmail.com",
              username: "Priam",
           },
        },
      servers: {
             1: {
                id: 1,
                name: "Troy",
                owner_id: 3,
             },
             2: {
                id: 2,
                name: "Myrmadons",
                owner_id: 2,
             },
             3: {
                id: 3,
                name: "Greece",
                owner_id: 1,
             },
       },
     channels: {
               1: {
                  id: 1,
                  name: "Trojan Wall",
                  server_id: 1,
               },
               2: {
                  id: 2,
                  name: "Greek army",
                  server_id: 1,
               },
               3: {
                  id: 3,
                  name: "Nemean Lion",
                  sever_id: 3,
               }
        },
     messages: {
               1: {
                  id: 1,
                  body: "I will fight bare handed",
                  author_id: 1,
                  channel_id: 3
               },
               2: {
                  id: 2,
                  body: "Our walls are impenetrable",
                  author_id: 2,
                  channel_id: 1
               },
               3: {
                  id: 3,
                  body: "I'm already inside",
                  author_id: 2,
                  channel_id: 1
               },
               4: {
                  id: 4,
                  body: "?",
                  author_id: 3,
                  channel_id: 1
               }
        },
     Joins: {
            1: {
                id: 1,
                user_id: 1,
                server_id: 3
            },

            2: {
                id: 2,
                user_id: 2,
                server_id: 1
            },
            3: {
                id: 3,
                user_id: 3,
                server_id: 1
            },
            4: {
                id: 4,
                user_id: 2,
                server_id: 2
            },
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