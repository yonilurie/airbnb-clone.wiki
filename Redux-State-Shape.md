## Airbnb Redux State Shape

```
store = {
    currentRoom {
        owner: { id, firstName, lastName},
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
         images: [imageUrl]
        address,
        avgStarRating,
        city,
        country,
        description,
        id,
        lat,
        lng,
        name,
        ownerId,
        previewImage,
        price,
        state,
        createdAt,
        updatedAt
        }
    }
    rooms: {
        [roomId]: {
            avgStarRating,
            city,
            country,
            description,
            id,
            lat,
            lng,
            name,
            ownerId,
            previewImage,
            price,
            state,
        }
    }
    session: {
        bookings: {
            [bookingId]: {
                Room: {
                    Owner: {firstName},      
                    city,
                    id,
                    previewImage,
                }
            }
        },
        reviews: {
            [reviewId]: {
                room: {
                    id,
                },
                Owner: {
                    firstName,
                    lastName,
                    id
                }
                id,
                review,
                roomId,
                stars,
                createdAt,
                updatedAt,
                userId
            }
        },
        rooms: {
                address,
                avgStarRating,
                city,
                country,
                description,
                id,
                lat,
                lng,
                name,
                ownerId,
                previewImage,
                price,
                state,
                createdAt,
                updatedAt
        }
        user: {
            id,
            firstName,
            lastName,
            email,
            username
        }
    },
}
```
