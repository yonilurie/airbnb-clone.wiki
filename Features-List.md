# Current Features

### User Authentication

* Login
  * Users can log in to an existing account. 

* Register
  * Users can create an account
  * username and email will be validated and must be unique before form submission

* Demo User 
  * For demo purposes a demo user option is available for login



### Rooms CRUD
* Create:
   * A registered user can host their own place for others to stay at
* Read:
   * Any user can view rooms and their comments, regardless of if they are logged in or not
* Update: 
   * A user can update the details of their room at any time
*Delete :
   * A user can delete their room, this will also remove all bookings and reviews for that room.
### Reviews CRUD
* Create:
   * A registered user can create a review for a room they have previously stayed at
* Read:
   * Any user can see the reviews of any room by visiting its page
* Update: 
   * A user can update their review at any time after they have created it
* Delete: 
   * A user can delete their review for a room and will be allowed to create a new review for that room



### Bookings CRUD
* Create:
   * A registered user can book a stay at a room
* Read:
   * A user can see when a room is booked, and a registered user can see their own booking on the my-trips page
* Update: 
   * A user can update their booking before their booking begins
* Delete: 
   * A user can cancel their booking at any date before their booking start date

### Google Maps API
* Google Maps API is used to show the location of a room.

### AWS s3
* AWS is used so users can upload images for their hosted rooms

## Future features
### Search bar to filter through rooms