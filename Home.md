Welcome to the AI-powered Room Booking System wiki!

# Project Charter — AI-powered Room Booking System

## 1. Project Overview
This project aims to build an AI‑powered meeting room booking system that:

1. Reduces the administrative workload on reception staff by automating room bookings and related tasks.
2. Minimises common issues such as double bookings, inappropriate room allocation (e.g., large rooms used by small groups), and misuse of specialised equipment rooms by users who do not require them.

## 2. Problem Statement
Currently, the meeting room booking is managed by reception staff. As a result, the organisation experiences issues, such as double booking, inappropriate room allocation and misuse of specialised equipment rooms. This leads to inefficient booking process and poor room utilisation.

## 3. Objectives
- implement a meeting room booking system to streamline the booking process.
- reduce the workload of reception staff by giving access to users who are the one using the room.
- improve utilisation of meeting rooms through better allocation and visibility.
- minimise misallocation and misuse of meeting rooms, especially specialised rooms.

## 4. Scope

### In‑Scope
- room addition, modification and deletion
- room searching by equipment, date and time and capacity 
- room booking and cancellation
- room booking records display
- user authorisation and authentication
- user addition and deactivation
- user access right: normal users, privileged users and administrators 
- meeting room utilisation report
- AI natural language room searching
- AI room utilisation insight

### Out‑of‑Scope
- room change

## 5. Stakeholders
- Product Owner: Admin department - defines requirements and priorities.
- Developer: Winnie Kwok - builds the system.
- Application Administrator: Admin department - manage rooms, equipment, user permissions and cancel rooms booked by others.
- Privileged User: Secretaries - book and cancel all rooms.
- Normal User: All staff - book and cancel non-specialised rooms.

## 6. High‑Level Requirements
- Administrators can add, modify and delete rooms(capacity and equipment).
- Administrators can add, modify and deactivate users(role).
- Administrators can book all available rooms and cancel all rooms.
- Administrators can retrieve meeting room utilisation report.
- Administrators can see room booking records.
- Administrators can use AI room utilisation insight to understand room utilisation patterns and get insights.
- Privileged Users can book all available rooms and cancel rooms booked by themselves.
- Normal Users can book and cancel non-specialised rooms booked by themselves.
- Privileged Users and Normal Users can see their booking records.
- Users can use AI natural language room searching function to search for available rooms. 

## 7. Success Criteria
- Users can search and book rooms easily.
- Administrator can manage rooms, users and booking effectively.
- Users can use AI features to help room booking.
- Administrator can use AI features to understand and optimise room utilisation. 

## 8. Risks and Mitigations

| Risk | Mitigation |
|------|------------|
| Limited experience with AI implementation and user authorisation and authentication | Allocated additional time for learning, prototyping and debugging |
| AI insights may not be useful or relevant to the organisation’s actual room usage patterns | Validate AI outputs using real utilisation data, refine prompts iteratively, and provide a fallback to the standard utilisation report |

## 9. Timeline
<head></head>
Phase | Description | Duration
-- | -- | --
Define scope, objectives, stakeholders, risks, and high‑level requirements | 1 week
Build room search, booking, cancellation, authentication, authorisation, utilisation report | 3–4 weeks
Implement AI natural‑language search and AI utilisation insights | 2–3 weeks
Test backend logic, AI accuracy, refine prompts, fix bugs | 1–2 weeks
Write documentation, prepare demo, final polish | 1 week

| **Phase** | **Description** | **Duration** |
| --- | --- | --- |
| **[[Requirements & Planning]]** | Define scope, objectives, stakeholders, risks, and high‑level requirements | 1 week |
| **[[Backend Core Development]]** | Build room search, booking, cancellation, authentication, authorisation, utilisation report | 3–4 weeks |
| **[[AI Feature Development]]** | Implement AI natural‑language search and AI utilisation insights | 2–3 weeks |
| **[[Testing & Refinement]]** | Test backend logic, AI accuracy, refine prompts, fix bugs | 1–2 weeks |
| **[[Documentation & Finalisation]]** | Write documentation, prepare demo, final polish | 1 week |