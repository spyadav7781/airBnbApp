# Hotel Booking System

A distributed, multi-tenant hotel booking platform built with Spring Boot, featuring real-time inventory management, payment integration, and sophisticated booking workflows.

## 🏗 Architecture & Technical Excellence

### Distributed Booking System
**Engineered a distributed, multi-tenant booking system** using Spring Boot, implementing a stateful reservation flow (`RESERVED → GUESTS_ADDED → PAYMENTS_PENDING → CONFIRMED`) to manage user sessions and prevent data inconsistencies across distributed environments.

### Concurrency & Inventory Integrity
**Solved the critical "overbooking" problem** by implementing pessimistic locking at the database level (`SELECT FOR UPDATE`), ensuring inventory integrity during high-concurrency booking scenarios and preventing double-booking incidents.

### Real-time Inventory Management
**Architected and implemented a real-time inventory management system** that:
- Automatically initializes room availability for a full year upon hotel activation
- Provides paginated search results with complex date-range and room-count filters
- Maintains real-time availability updates across all booking operations

## 💳 Payment Integration & Financial Systems

### Stripe Payment Gateway
**Integrated Stripe Payment Gateway end-to-end**, implementing:
- Checkout Sessions for seamless frontend payment experience
- Secure webhook handler to asynchronously confirm bookings
- Inventory updates only upon successful payment confirmation
- System reliability through event-driven payment processing

### Dynamic Pricing Engine
**Designed and implemented a scheduled dynamic pricing engine** that:
- Recalculates room prices hourly based on demand patterns
- Utilizes Strategy Pattern for flexible pricing algorithms
- Stores pre-computed minimum prices for efficient search operations
- Adapts pricing strategies based on market conditions

## 🔐 Security & Access Control

### Role-Based Access Control (RBAC)
**Developed a robust RBAC system with JWT authentication**, securing API endpoints to ensure:
- Users can only manage their own hotels, bookings, and guest profiles
- Admins have elevated privileges for system-wide management
- Secure token-based authentication with proper expiration
- Fine-grained authorization for all business operations

## 🚀 Core Features

### Booking Management
- **Stateful Reservation Flow**: Guided booking process with clear state transitions
- **Guest Management**: Comprehensive guest profile handling with multiple guests per booking
- **Inventory Control**: Real-time room availability tracking and updates
- **Booking Modifications**: Flexible booking changes and cancellations

### Hotel & Room Management
- **Multi-tenancy Support**: Isolated data and operations for multiple hotel owners
- **Room Configuration**: Flexible room types, amenities, and pricing structures
- **Availability Scheduling**: Automated availability initialization and management
- **Search & Discovery**: Advanced search with multiple filters and pagination

### Reporting & Analytics
- **Owner Analytics**: Comprehensive reporting on bookings, revenue, and performance
- **Revenue Tracking**: Total confirmed bookings and revenue analytics
- **Booking Insights**: Average booking value and occupancy rate calculations
- **Custom Date Ranges**: Flexible reporting periods for business intelligence

## 🛠 Technology Stack

### Backend Framework
- **Spring Boot 3.x** - Main application framework
- **Spring Security** - Authentication and authorization
- **Spring Data JPA** - Database operations and repository pattern
- **Spring Transaction Management** - ACID compliance

### Database & Persistence
- **MySQL 8.0** - Primary relational database
- **Hibernate** - ORM with pessimistic locking support
- **Database-level Locking** - `SELECT FOR UPDATE` for concurrency control

### Payment & External Services
- **Stripe API** - Payment processing and checkout sessions
- **Webhook Handling** - Asynchronous payment confirmation
- **RESTful APIs** - External service integrations

### Security & Authentication
- **JWT Tokens** - Stateless authentication
- **Role-Based Access Control** - Fine-grained authorization
- **Password Encryption** - Secure credential storage

## 📊 System Architecture

### Booking State Management
