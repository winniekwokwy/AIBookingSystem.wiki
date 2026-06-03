Welcome to the AI-powered Room Booking System wiki!

# Project Charter — AI-powered Room Booking System

## 1. Project Overview
This project aims to build an AI‑powered meeting room booking system that:

1. Reduces the administrative workload on reception staff by automating room bookings and related tasks.
2. Minimises common issues such as double bookings and human errors.

## 2. Problem Statement
Currently, the meeting room booking is managed by reception staff. As a result, the organisation experiences human errors and double booking issues. This leads to inefficient booking process and poor room utilisation.

## 3. Objectives
- implement a meeting room booking system to streamline the booking process.
- reduce the workload of reception staff by giving access to users who are the one using the room.

## 4. Scope

### In‑Scope
- room addition 
- room searching by date and time 
- room booking and cancellation
- room booking records display
- user authorisation and authentication
- user addition 
- user access right: normal users and administrators
- AI summarisation
- natural language booking
- semantic room searching
- conversational agent

### Out‑of‑Scope
- room modification and deletion
- room searching by equipment and capacity
- user deactivation
- privileged users
- meeting room utilisation report

## 5. Stakeholders
- Product Owner: Admin department - defines requirements and priorities.
- Developer: Winnie Kwok - builds the system.
- Application Administrator: Admin department - manage rooms, equipment, user permissions and cancel rooms booked by others.
- User: All staff - book and cancel rooms.

## 6. High‑Level Requirements
- Administrators can add rooms.
- Administrators can add users.
- Administrators can book all available rooms and cancel all rooms.
- Administrators can see room booking records.
- Users can book and cancel rooms booked by themselves.
- All Users can use AI features.

## 7. Success Criteria
- Users can search and book rooms easily.
- Administrator can manage rooms, users and booking effectively.
- Users can use AI features to help room booking.

## 8. Risks and Mitigations

| Risk | Mitigation |
|------|------------|
| Limited experience with AI implementation and user authorisation and authentication | Allocated additional time for learning, prototyping and debugging |

## 9. Timeline
| **Phase** | **Description** | **Duration** |
| --- | --- | --- |
| **Requirements & Planning** | Define scope, objectives, stakeholders, risks, and high‑level requirements | 1 week |
| **Backend Core Development** | Build room search, booking, cancellation, authentication, authorisation, utilisation report | 3–4 weeks |
| **AI Feature Development** | Implement AI natural‑language search and AI utilisation insights | 2–3 weeks |
| **Testing & Refinement** | Test backend logic, AI accuracy, refine prompts, fix bugs | 1–2 weeks |
| **Documentation & Finalisation** | Write documentation, prepare demo, final polish | 1 week |
