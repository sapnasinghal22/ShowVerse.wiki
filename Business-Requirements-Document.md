#### What is a BRD (Business Requirements Document)?   
The BRD focuses on **WHY** the product is needed. It is a strategic document created early in the project to define business goals, align stakeholders, and justify the investment.    

**Focus**: The business objective, high-level requirements, and desired outcomes.   
**Main Goal**: Why are we building this? (e.g., "Increase revenue by 10%").   
**Target Audience**: Executives, business stakeholders, project managers, stakeholders.   
**Key Contents**: Executive summary, business goals & KPIs, project scope (in-scope/out-of-scope), risks, and ROI analysis.   


***


# Overview  
Project: Showverse - Movie Ticket Booking System  
Stakeholders: Product Owner; Dev Lead; QA; DevOps; Security; Finance  
Goal: Build an industry‑standard ticketing backend supporting concurrent bookings, email notifications, secure auth, and event‑driven processing. 

# Business Objectives
- Reduce double‑booking risk to near zero during peak load.
- Deliver booking confirmation emails within 30s of successful booking.
- Support 10k concurrent users for demo scale; design for horizontal scale.

# Success Metrics
- Booking conflict rate < 0.01% under load test.
- 99.9% API uptime in staging demo window.
- Email delivery rate > 98% for confirmations.

# High Level Scope
- In scope: User auth, movie/theater/show CRUD, seat selection with optimistic locking, booking workflow, simulated payments, email notifications via JavaMailSender, Kafka for async notifications.
- Out of scope: Payment gateway production integration, mobile apps (optional later).
