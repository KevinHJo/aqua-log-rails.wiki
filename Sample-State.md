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
        name: 'tank1',
        ownerId: 1
         }
    },
    channels: {
      1: {
        id: 1,
        name: 'channel1'
        private: false,
        serverId: 1
      }
    }
    posts: {
      1: {
        id: 1,
        body: "post1",
        authorId: 2,
        channelId: 1
      },
      2: {
        id: 2,
        body: "post2",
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