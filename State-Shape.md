```javascript
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "picklesofdeath",
        email: "pickles@gmail.com",
        elo: 420,
        friendIds: [2, 5]
      },
      2: {
        id: 2,
        username: "Jim Zimbabawe",
        email: "zimbab@gmail.com",
        elo: 240,
        friendIds: [1, 5]
      },
      5: {
        username: "steevee",
        email: "ecksdee@gmail.com",
        elo: 630,
        friendIds: [1, 2]
      }
    },
    friends: {
      1: {
        id: 1
        
      }
    },
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password"],
  },
  session: { currentUserId: 5 }
}
```