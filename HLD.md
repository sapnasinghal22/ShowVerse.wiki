# ## High-Level Design – Online Ticket Booking System

This system is designed to handle high user traffic for browsing movies, selecting seats, and booking tickets efficiently while preventing issues like double booking.# 

The architecture follows a scalable and distributed approach using load balancing, caching, and multiple application servers.


<img width="901" height="359" alt="Untitled Diagram drawio (1)" src="https://github.com/user-attachments/assets/abba8e86-4e40-4521-9731-52604529fdc1" />


## ### Components Overview:

*** **Client****: Users access the system via web or mobile applications.
*** **CDN****: Serves static content like images, posters, and UI assets to reduce latency.
*** **Load Balancer****: Distributes incoming traffic across multiple servers to ensure availability and reliability.
*** **Application Servers****: Handle business logic such as user authentication, movie listing, seat booking, and payments.
*** **Cache (Redis)****: Stores frequently accessed data like movie listings and seat availability for faster response.
*** **Database****: Stores persistent data such as users, bookings, and transaction details.
*** **External Services****: Includes payment gateway and notification services.


