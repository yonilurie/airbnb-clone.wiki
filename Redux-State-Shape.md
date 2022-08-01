## Airbnb Redux State Shape
```
store = {
    currentRoom {
        Owner: { id, firstName, lastName},
        Reviews: {
            [reviewId]: {
                User: { id, firstName, lastName},
                id.
                review,
roomId,
stars,
createdAt,
updatedAt,
userId
 
            }
         images: [...Room images]
        ...Room info
        }
    }
    rooms: {
        ...All rooms indexed by roomId

       [roomId]: {
           ...Room Info
       }
    }
    session: {
        bookings: {
            [bookingId]: {...Users bookings info}
        },
        reviews: {
            [reviewId]: {...Users reviews info}
        },
        rooms: {
            ...Users owned rooms info
        }
        user: {
            id, firstName, lastName, email, username
        }
    },
}