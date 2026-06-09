System overview: 
[System Diagram](https://www.canva.com/design/DAHLsWT6VEs/TuzSNgoExnWZqntdvaK06g/edit?ui=e30)

Technology stack: 

Frontend
* .NET

Backend
* .NET

Database
* PostgreSQL

Version Control/DevOps
* GitHub

Deployment/Hosting
* Railway

AI Services
* OpenAI API


API design: [list your endpoints — method, URL, purpose, authentication required]

 Method | URL | Purpose | Authentication required |
|------|--------------|--------------|------|
| GET | /api/BookingController/        | To get all bookings | Yes |
| GET | /api/BookingController/{UserId}        | To get bookings by user | Yes |
| POST | /api/BookingController/{Booking}        | To book a room  | Yes |
| PATCH | /api/BookingController/{Booking}        | To update a booking  | Yes |
| GET | /api/RoomController/        | To get all rooms  | Yes |
| GET | /api/RoomController/{status}        | To get rooms by status | Yes |
| POST | /api/RoomController/{Room}        | To add a room  | Yes |
| GET | /api/UserController/       | To get all users | Yes |
| GET | /api/UserController/{UserId}        | To get a user | Yes |
| POST | /api/UserController/{User}        | To create a user  | Yes |



Data model: 
[Data Model](https://www.canva.com/design/DAHLtE_1JnQ/OfIwphpN5JjwQjjevPJv5w/edit?ui=e30)


AI integration: [describe how AI features connect to the rest of the system]

Deployment: [README](https://github.com/winniekwokwy/AIBookingSystem/blob/main/README.md)

Design decisions: [record key decisions you made and why — valuable for interviews]
