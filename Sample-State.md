```javscript...
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "user1",
        email: 'user1@email.com       
      },
      2: {
        id: 2,
        username: "user2",
        email: 'user1@email.com
      }
    },
    tanks: {
      1: {
        id: 1,
        name: 'Waterbox P25',
        ownerId: 1
         },
      2: {
        id: 2,
        name: 'RedSea Reefer',
        ownerId: 1
         }
    },
    logs: {
      1: {
        id: 1,
        userId: 1,
        tankId: 1,
        log_type: "ammonia",
        value: 0.5,
        date: "03/20/2022"
      }
    }
    posts: {
      1: {
        id: 1,
        body: "this is the first post to the aqua log rails forum",
        authorId: 2,
        channelId: 1
      },
      2: {
        id: 2,
        body: "this is a reply to the first post to the aqua log rails forum",
        parentId: 1
        authorId: 1,
        channelId: 1
      },
      3: {
        id: 3,
        body: "post3",
        authorId: 1,
        channelId: 1
      }
    },
  },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    postForm: ["Post body cannot be blank"],
  },
  session: { currentUserId: 2 }
}
```