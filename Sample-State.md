
     {
     entities: {

        users: {
            1: {
                 id: 1,
                 username: 'thansen29',
                 workout_ids: [15, 16],
                 route_ids: [1]
                }
            2: {
                 id: 2,
                 username: 'chansen139',
                 workout_ids: [],
                 route_ids: []
                }
               },
     workouts: {
         15: {
              id: 15,
              user_id: 1
              sport: run,
              title: Evening run,
              distance: 3,
              unit: mile,
              duration: 0.5, (hours)
              type: 'workout',
              date: 12/20/17,
              time: 7:00pm,
              description: "new personal best!"
             },
         16: {
              id: 16,
              user_id: 1
              sport: run,
              title: Morning run,
              distance: 3,
              unit: mile,
              duration: 0.75, (hours)
              type: 'workout',
              date: 12/20/17,
              time: 7:00am,
              description: "early wakeup run"
             },              
     Routes: {
           1: {
               id: 1,
               user_id 1,
               start_point: 22W 38th Street, New York, NY 10018,
               end_point: 33W 8th Street, New York, NY 10018,
               distance: 3,
               unit: miles,
               elevation,
               creation_date: 12/19/17
              }

             }
            },

    
    session: {
              id: 1
             },
         ui: {
       errors: {
             sessionErrors: ['Incorrect username/password combination'],
             workoutErrors: ['Some fields cannot be left blank'],
               routeErrors: ['Invalid route']
               }
             }
```}