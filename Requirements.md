 User Stories | Acceptance Criteria |
|------|--------------|
| As an administrator, I want to add rooms | - A room is created in the database with "Available" as the status./n - An audit log entry is created recording who created a room and when. |
| As an administrator, I want to add users | - A user is created in the database with "Active" as the status./n - An audit log entry is created recording who created a user and when. |
| As an administrator, I want to cancel others' bookings | - The booking status changes to "Cancelled" in the database./n - A booking slot becomes available for others to book./n - An audit log entry is created recording who cancelled the booking and when. |
| As an administrator, I want to see all bookings | - All bookings are retrieved. |
| As a user, I want to book rooms | - A booking is created in the database with "Active" as the status./n - A booking slot becomes unavailable for others to book./n - An audit log entry is created recording who made the booking and when. |
| As a user, I want to cancel my booking | - The booking status changes to "Cancelled" in the database./n - A booking slot becomes available for others to book./n - An audit log entry is created recording who cancelled the booking and when./n - A user can only cancel their own bookings, not others' booking. |
| As a user, I want to see my bookings | - All bookings by the user are retrieved. |      |
