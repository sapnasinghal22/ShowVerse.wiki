User Personas
- End User: Browse shows, select seats, pay, receive ticket email.
- Admin: Manage movies, theaters, shows, view bookings.
Functional Requirements
- User Management
- Register/Login with Spring Security; JWT tokens for APIs.
- Catalog
- CRUD for movies, theaters, screens, shows.
- Seat Selection
- Real‑time availability check; optimistic locking on seat rows to prevent double booking.
- Booking Workflow
- Reserve seats → simulate payment → confirm booking → emit Kafka event for notifications.
- Notifications
- Email confirmation using Spring Boot Mail; include QR code payload.
Non Functional Requirements
- Tech Stack: Java 21, Spring Boot, Spring Data JPA, MySQL, Kafka, Redis (optional seat locks), Docker.
- Performance: 95th percentile booking latency < 500ms (API), email within 30s.
- Security: OWASP controls, rate limiting, encrypted secrets.
