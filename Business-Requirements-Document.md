Overview  
Project: Showverse - Movie Ticket Booking System  
Stakeholders: Product Owner; Dev Lead; QA; DevOps; Security; Finance  
Goal: Build an industry‑standard ticketing backend supporting concurrent bookings, email notifications, secure auth, and event‑driven processing. 

Business Objectives
- Reduce double‑booking risk to near zero during peak load.
- Deliver booking confirmation emails within 30s of successful booking.
- Support 10k concurrent users for demo scale; design for horizontal scale.

Success Metrics
- Booking conflict rate < 0.01% under load test.
- 99.9% API uptime in staging demo window.
- Email delivery rate > 98% for confirmations.

High Level Scope
- In scope: User auth, movie/theater/show CRUD, seat selection with optimistic locking, booking workflow, simulated payments, email notifications via JavaMailSender, Kafka for async notifications.
- Out of scope: Payment gateway production integration, mobile apps (optional later).
