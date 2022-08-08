## Airbnb Redux State Shape

```
store = {
    currentRoom {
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
        updatedAt,
        owner: { id, firstName, lastName},
        reviews: {
            [reviewId]: {
                guest: { id, firstName, lastName},
                id,
                review,
                roomId,
                stars,
                createdAt,
                updatedAt,
                userId
            }
        images: [imageUrl],
        }
    },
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
    },
    session: {
        bookings: {
            [bookingId]: {
                room: {
                    owner: {firstName},      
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
                owner: {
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
