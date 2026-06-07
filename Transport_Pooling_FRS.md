Here is the cleaned Functional Requirements Specification (FRS) with the Mermaid diagram integrated and citations removed.

# Functional Requirements Specification (FRS)
## Project: SmartTransport Pooling System (Companies & Colleges)

**Version:** 1.1  
**Status:** Draft  
**Backend:** Spring Boot  
**Frontend:** Angular  

---

## 1. Introduction
The SmartTransport Pooling System is a web-based platform designed to facilitate carpooling and ride-sharing specifically for corporates and colleges.
---

## 2. System Workflow
This diagram illustrates the core interaction between Drivers, Passengers, and the Backend System.

```mermaid
sequenceDiagram
    participant D as Driver
    participant S as Spring Boot Backend
    participant P as Passenger

    Note over D,P: User Registration (Org Email Required)
    
    D->>S: Create Trip (Set Seats & Custom Price)
    S-->>D: Trip Confirmed
    
    P->>S: Search Rides (Filter by Price/Route)
    S-->>P: Return Available Rides
    
    P->>S: Request to Join Trip
    S->>D: Notify Driver of Request
    
    D->>S: Approve Passenger
    S->>P: Booking Confirmed (Seat Count Updated)
    
    Note over D,P: Trip Starts (Real-time Tracking)
    S->>P: Live Driver Location (WebSockets)
```

---

## 3. Functional Requirements (FR)

### 3.1 User Management & Authentication
| ID | Requirement | Description |
|:---|:---|:---|
| FR-1.1 | Organization Registration | Systems must allow the Admin to whitelist specific email domains (e.g., @company.com, @college.edu). |
| FR-1.2 | User Sign-up | Users must register using their official organization email. |
| FR-1.3 | Secure Login | Authentication via JWT (JSON Web Tokens) with Role-Based Access Control (RBAC). |
| FR-1.4 | Profile Management | Users can manage their profile, including contact info and driver-specific documentation. |
| FR-1.5 | Driver Onboarding | Drivers must register vehicle details, license info, and total seat capacity for admin approval. |

### 3.2 Trip & Pricing Management
| ID | Requirement | Description |
|:---|:---|:---|
| FR-2.1 | Create Trip | Drivers can post a ride by specifying origin, destination, departure time, and available seats. |
| FR-2.2 | Set Recurring Trips | Option to set trips for the whole week (e.g., Mon-Fri 9:00 AM). |
| FR-2.3 | **Custom Pricing** | Drivers can set a specific price per seat for each trip posted. |
| FR-2.4 | **Daily/Weekly Rates** | Drivers can define a flat daily rate for recurring commutes. |
| FR-2.5 | Trip Modification | Drivers can edit or cancel a trip or update pricing up to 30 minutes before departure. |
| FR-2.6 | Passenger Approval | Drivers can choose between "Auto-Accept" or "Manual Review" for join requests. |

### 3.3 Ride Discovery & Booking
| ID | Requirement | Description |
|:---|:---|:---|
| FR-3.1 | Search Trips | Passengers can search for rides by entering pickup/drop-off locations and time. |
| FR-3.2 | Advanced Filtering | Filter rides by Price Range, Gender (same-gender pooling), Department, or Driver Rating. |
| FR-3.3 | Join Request | Passengers can send a request to join a trip and view the total calculated fare. |
| FR-3.4 | Real-time Seat Count | The system must decrement available seats automatically upon booking confirmation. |

### 3.4 Live Tracking & Maps
| ID | Requirement | Description |
|:---|:---|:---|
| FR-4.1 | Route Visualization | Display the route on a map using Google Maps or Leaflet API. |
| FR-4.2 | Real-time Location | Passengers can see the driver's live location once the trip starts (using WebSockets). |
| FR-4.3 | Proximity Alerts | Notify passengers when the driver is within 500 meters of the pickup point. |

---

## 4. Non-Functional Requirements (NFR)

### 4.1 Security & Performance
| ID | Requirement | Description |
|:---|:---|:---|
| NFR-1.1 | Data Encryption | All sensitive data must be encrypted at rest and in transit (HTTPS/SSL). |
| NFR-2.1 | Response Time | API responses should be returned within < 200ms for 95% of requests. |
| NFR-2.2 | Concurrency | System must support 500+ concurrent users during peak rush hours. |

---

## 5. Technical Stack
- **Frontend:** Angular 16+, Bootstrap/Tailwind CSS, RxJS.
- **Backend:** Spring Boot 3.x, Spring Security, Spring Data JPA.
- **Database:** PostgreSQL (PostGIS for location queries).
- **Real-time:** WebSockets (STOMP).
- **Maps:** Google Maps Platform or OpenStreetMap.