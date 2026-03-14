#### What is a PRD (Product Requirements Document)?   
The PRD focuses on **HOW** the product will behave. It is a tactical document that translates the business goals from the BRD into specific, actionable instructions for the engineering, design, and QA teams.    

**Focus**: Product features, functionality, and user experience.   
**Main Goal**: What exactly are we building and how does it work?.   
**Target Audience**: Developers, Designers, QA Engineers.   
**Key Contents**: Detailed features, user stories (As a user, I want to...), UI/UX mockups, acceptance criteria, dependencies, and non-functional requirements (e.g., security, speed).    


***

# Overview   
### Project   
**ShowVerse** : MVP (Minimal ViableProduct)      
### Purpose   
Build a lean, production‑style backend using Java 21 and Spring Boot that demonstrates secure user authentication, seat selection with basic concurrency protection, a booking workflow, and email confirmations. The PRD focuses on an achievable MVP suitable for learning and portfolio demonstration.   

# Goals and Success Metrics   
### Primary Goal   
Deliver a reliable booking flow that prevents obvious double bookings and sends timely booking confirmations.   
### Success Metrics   
• 	Booking conflict rate under demo load < 1%.   
• 	Booking API 95th percentile latency < 1 second.   
• 	Email confirmations delivered within 60 seconds for 90% of bookings.   
• 	Core unit and integration test coverage for booking, auth, and seat flows.   

### User Personas and Scope    
##### User Personas    
• 	End User: Registers, logs in, browses shows, selects seats, completes booking, receives email ticket.   
• 	Admin: Creates movies, theaters, screens, shows, and manages bookings.   
• 	Support: Looks up bookings and resends confirmations.   
##### In Scope for MVP   
• 	User registration and login with JWT.   
• 	Movie, theater, screen, and show listing with admin CRUD.   
• 	Seat map per show with states AVAILABLE, HELD, BOOKED.   
• 	Hold API with TTL and confirm API to finalize booking.   
• 	Simple payment simulator for testing.   
• 	Email confirmation with booking summary and booking code or QR.   
• 	Basic unit and integration tests and run instructions.   
##### Out of Scope for MVP    
• 	Production payment gateway integration.   
• 	Full microservices architecture, Kafka, or Redis (optional later).   
• 	Frontend single page application beyond simple demo pages.    

# Functional Requirements    
##### Authentication and Authorization   
• 	Register and login endpoints with JWT based authentication.   
• 	Roles: USER and ADMIN. Admin endpoints require admin role.    
##### Catalog Management    
• 	Public endpoints to list movies and shows with pagination.    
• 	Admin endpoints to create update and delete movies theaters screens and shows.   
• 	Admin can define a seat map when creating a show.    
##### Seat Model and Availability   
• 	Seat states: AVAILABLE, HELD, BOOKED.   
• 	Holds created via a hold API return a holdId and expiry TTL (default 5 minutes).   
• 	Holds expire automatically and release seats if not confirmed.    
#####  Booking Workflow   
• 	Flow: select seats → create hold → simulate payment → confirm booking → persist booking → send confirmation email.   
• 	Concurrency protection using database transactions and optimistic locking on seat rows.   
• 	On optimistic lock conflict return a clear conflict response instructing client to refresh seat map.   
##### Payment Simulation     
• 	Pluggable payment simulator that deterministically returns success or failure for testing.   
• 	Failed payments release held seats.   
##### Email Notifications   
• 	Send confirmation email on successful booking with booking summary and booking code or QR.    
• 	Synchronous email sending acceptable for MVP; asynchronous queue optional for responsiveness.    
• 	Admin endpoints to resend confirmation emails.   
##### # Admin and Support Tools   
• 	Admin can cancel bookings which releases seats and optionally notifies users.   
• 	Support can lookup bookings by booking code or user email and resend confirmations.   

# Non Functional Requirements
### Technology Stack
• 	Java 21, Spring Boot, Spring Data JPA, MySQL for production or H2 for local development, Spring Security, JavaMailSender.
### Performance and Scalability
• 	Stateless API servers suitable for horizontal scaling.
• 	Connection pooling and simple caching for catalog reads.
• 	Design booking confirm path for strong consistency at confirm time.
### Reliability and Consistency
• 	Use DB transactions and optimistic locking to ensure seat state consistency at confirm time.
• 	Holds are ephemeral and cleaned up automatically.
### Security
• 	JWT tokens with reasonable expiry and refresh strategy.
• 	Input validation and parameterized queries.
• 	Rate limiting on auth and booking endpoints.
• 	Secrets stored in environment variables or a secrets manager.
• 	TLS for all deployed traffic.
### Testing and Observability
• 	Unit tests with JUnit and Mockito.
• 	Integration tests using H2 or Testcontainers.
• 	Basic metrics and structured logs for booking throughput and failures.
• 	Optional tracing for end to end flows.
### Deployability
• 	Provide a Dockerfile for containerized runs.
• 	Simple local profile using H2 for quick demos.
• 	CI pipeline to run tests and build artifacts.

# Roadmap and Acceptance Criteria     
### Roadmap Sprints    
• 	Sprint 1 Minimal MVP (1–2 weeks)    
• 	Implement auth register and login, movie and show listing, DB schema, admin CRUD.      
• 	Unit tests for auth and catalog.    
• 	Sprint 2 Booking Core (1–2 weeks)      
• 	Implement seat model, hold API, confirm API, optimistic locking, payment simulator.        
• 	Integration tests for booking flow and conflict handling.      
• 	Sprint 3 Notifications and Polish (1 week)      
• 	Implement email confirmations, booking code or QR, admin cancel and resend.       
• 	Basic load test and bug fixes.       
• 	Optional Sprint 4 Enhancements     
• 	Add Redis for ephemeral holds, async email via a queue, Docker compose and CI improvements.       
### Acceptance Checklist for QA     
• 	[ ] User registration and JWT login work end to end.    
• 	[ ] Admin can create shows and define seat maps.       
• 	[ ] User can create a hold and confirm booking; confirmed seats become BOOKED.    
• 	[ ] Concurrent confirm attempts for the same seat result in only one success and others return a conflict response.    
• 	[ ] Successful booking triggers an email confirmation.    
• 	[ ] Failed payment releases held seats.    
• 	[ ] Basic unit and integration tests pass in CI.       