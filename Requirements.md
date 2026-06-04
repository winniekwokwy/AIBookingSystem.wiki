   User Stories   | Acceptance Criteria |
|--------------|--------------|
| As an administrator, I want to add rooms so that there are rooms for booking| * A room is created in the database with "Available" as the status. * An audit log entry is created recording who created a room and when. |
| As an administrator, I want to add users so that users can manage meeting room booking | * A user is created in the database with "Active" as the status. * An audit log entry is created recording who created a user and when. |
| As a user/administrator, I want to book rooms | * A booking is created in the database with "Active" as the status. * A booking slot becomes unavailable for others to book. * An audit log entry is created recording who made the booking and when. |
| As a user/administrator, I want to cancel my booking | * The booking status changes to "Cancelled" in the database. * A booking slot becomes available for others to book. * An audit log entry is created recording who cancelled the booking and when. * A user can only cancel their own bookings, not others' booking. |
| As a user/administrator, I want to see my bookings | * All bookings by the user are retrieved. |
