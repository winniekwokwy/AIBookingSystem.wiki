   User Stories   | Acceptance Criteria |
|--------------|--------------|
| As an administrator, I want to add rooms so that there are rooms for booking| * A room is created in the database with "Available" as the status. * An audit log entry is created recording who created a room and when. |
| As an administrator, I want to add users so that users can manage meeting room booking | * A user is created in the database with "Active" as the status. * An audit log entry is created recording who created a user and when. |
| As a user/administrator, I want to book rooms | * A booking is created in the database with "Active" as the status. * A booking slot becomes unavailable for others to book. * An audit log entry is created recording who made the booking and when. |
| As a user/administrator, I want to cancel my booking so that the room becomes available for others. | * The booking status changes to "Cancelled" in the database. * A booking slot becomes available for others to book. * An audit log entry is created recording who cancelled the booking and when. * A user can only cancel their own bookings, not others' booking. |
| As a user/administrator, I want to see my bookings so that I can manage them. | * All bookings by the user are retrieved. |
| As a user/administrator, I want to know the overall situation of the meeting rooms, e.g. utilisation, availability, etc... | * The status of meeting rooms are summarised. |
| As a user/administrator, I want to book a meeting rooms by specifying the criteria. | * A meeting room is booked based on the users' requirements. |
| As a user/administrator, I want to be able to talk to meeting room AI before booking a room. | * Sensible conversation is conducted with users. |