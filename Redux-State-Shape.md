```js
store = {
    session: {},
    rooms: {
        roomId: {
            roomData,
            reviews:{
                reviewId: {
                        reviewData,
                        user: {userData for who reviewed}
                    }
            },
        },
    }
    bookings: {
        bookingId: {
            bookingData,
            user: {userData of user that booked}.
            room: {spotData for the booking}
        },
    }
    roomImages: {
        room: {images of a room}
    }

    reviewImages: {
        review: {images from a review}
    }
}
```