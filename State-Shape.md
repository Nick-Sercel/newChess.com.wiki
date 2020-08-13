```javascript
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "picklesofdeath",
        email: "pickles@gmail.com",
        elo: 420,
        friendIds: [2, 5],
        goalIds: [1],
        gameIds: [1],
      },
      2: {
        id: 2,
        username: "Jim Zimbabawe",
        email: "zimbab@gmail.com",
        elo: 240,
        friendIds: [1, 5],
        goalIds: [],
        gameIds: [1],
      },
      5: {
        username: "steevee",
        email: "ecksdee@gmail.com",
        elo: 630,
        friendIds: [1, 2],
        goalIds: [],
        gameIds: [],
      }
    },
    friends: {
      1: {
        id: 1,
        central_user_id: 1,
        foreign_user_id: 2,
      },
      2: {
        id: 2,
        central_user_id: 2,
        foreign_user_id: 5,
      },
      3: {
        id: 3,
        central_user_id: 5, 
        foreign_user_id: 1
      }
    },
    goals: {
      1: {
        id: 1,
        title: 'My First Goal!',
        body: 'Learn the rules of the game',
        user_id: 1,
      }
    },
    games: {
      1: {
        id: 1,
        central_user_id: 1,
        foreign_user_id: 2,
        winner_id: 1,
        moves_list: 'e4 e5 Qh5 Nc6 Bc4 Nf6 Qxf7'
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