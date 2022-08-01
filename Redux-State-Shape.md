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
                    Owner: { id, firstName, lastName},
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
        },
        reviews: {
            [reviewId]: {
                Room: {
                    address,
                    city,
                    country,
                    id,
                    lat,
                    lng,
                    name,
                    ownerId,
                    price,
                    state,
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
