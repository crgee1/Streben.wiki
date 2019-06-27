``` javascript
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "Sonic",
        routes: [1,2],
        workouts: [1,2],
        friends: [2]
      },
      2: {
        id: 1,
        username: "Knuckles",
        routes: [3],
        workouts: [3],
        friends: [1]
      },
      3: {
        id: 1,
        username: "Tails",
        routes: [4],
        workouts: [4],
        friends: []
      }
    }, 
    routes: {
        1: {
            id: 1,
            user_id: 1,
            distance: 3,
            duration: 00:30,
            elevation: 100,
            name: 'loop run',
            description: 'point a to b'
        },
        2: {
            id: 2,
            user_id: 1,
            distance: 2,
            duration: 00:45,
            elevation: 200,
            name: 'stright line',
            description: 'no round trip'
        }
    },
    workouts: {
        1: {
            id: 1,
            user_id: 1,
            distance: 7,
            duration: 01:30,
            elevation: 630,
            name: 'loop run',
            workout_type: 'run'
            description: 'gotta go fast'
        },
        2: {
            id: 2,
            user_id: 1,
            distance: 10,
            duration: 02:45,
            elevation: 400,
            name: 'tourny',
            workout_type: 'race'
            description: 'gotta go faster'
        }
    },
    comments: {
        1: {
            id: 1,
            user_id: 1,
            workout_id: 3,
            body: 'keep it up!'
        },
        2: {
            id: 2,
            user_id: 2,
            workout_id: 3,
            body: 'wow!!!'
        },
        3: {
            id: 1,
            user_id: 1,
            workout_id: 1,
            body: 'new personal record'
        }
    }
  },
  ui: {
      loading: true/false
  },
  errors: {
      login: ["Incorrect username/password combination"],
      commentForm: ["Comment body cannot be blank"]
  },
  session: { currentUserId: 1 }
}