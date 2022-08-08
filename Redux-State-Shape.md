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
                Room: {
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
