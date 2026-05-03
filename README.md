# 🎢 Disney Guest Experience Optimization System

> **CIS 380 – System Analysis & Design** | Minnesota State University, Mankato  
> **Stack:** UML · SDLC · MySQL · System Design · WBS

---

## Overview

A full system design project modeling an optimized guest experience platform for a Disney-style theme park. The system covers ride booking, itinerary planning, MagicBand integration, notifications, hotel reservations, and real-time feedback — designed across 4 SDLC phases with complete UML documentation and a working database demo.

---

## System Modules

The Work Breakdown Structure (WBS) defines 9 top-level system components:

| Module | Key Features |
|---|---|
| **1. Ride Booking** | Reservation → Payment → Check Time → Sync Band |
| **2. Itinerary Planner** | Preference selection → Auto-plan → Update Info |
| **3. MagicBand** | Tap → Pay Link → View Receipt |
| **4. Notifications** | Send message → Format → Retry on failure |
| **5. System Setup** | Fix lag → Setup infrastructure |
| **6. Data Tables** | Field definitions → Business rules |
| **7. UI/UX** | Review UI → Improve UX feedback loop |
| **8. Queue Fix** | Crowd management → Wait time optimization |
| **9. Feedback** | Feedback form → Save & Analyze |

---

## Database Design

### Entity-Relationship Model

Five core tables modeled in MySQL:

```sql
Guests         — guest_id, first_name, last_name, email, phone
Rides          — ride_id, ride_name, location, capacity, status
RideBookings   — booking_id, guest_id, ride_id, booking_time
Hotels         — hotel_id, hotel_name, location, price_per_night
Reservations   — reservation_id, guest_id, hotel_id, check_in_date, check_out_date
Payments       — payment_id, guest_id, amount, payment_method, payment_date
Feedback       — feedback_id, guest_id, ride_id, rating, comment
```

### Sample Queries

```sql
-- Guest + ride bookings (JOIN)
SELECT g.first_name, g.last_name, r.ride_name, rb.booking_time
FROM RideBookings rb
JOIN Guests g ON rb.guest_id = g.guest_id
JOIN Rides r ON rb.ride_id = r.ride_id;

-- Average ride ratings
SELECT r.ride_name, AVG(f.rating) AS avg_rating, COUNT(f.feedback_id) AS num_reviews
FROM Feedback f
JOIN Rides r ON f.ride_id = r.ride_id
GROUP BY r.ride_name;

-- Hotel reservations per guest
SELECT g.first_name, g.last_name, h.hotel_name, r.check_in_date, r.check_out_date
FROM Reservations r
JOIN Guests g ON r.guest_id = g.guest_id
JOIN Hotels h ON r.hotel_id = h.hotel_id;
```

---

## SDLC Deliverables

| Phase | Deliverable | Contents |
|---|---|---|
| Phase 1 | Project Kickoff | Scope, stakeholder analysis, initial requirements |
| Phase 2 | System Design | UML diagrams, WBS, data dictionary, ERD |
| Phase 3 | Prototype | Database schema, sample data, query demos |
| Phase 4 | Final Report | Full system documentation, lessons learned |

---

## Project Structure

```
disney-optimization-system/
├── sql/
│   └── DB_Demo_Disney_Guest_Experience.sql   # Full schema + demo queries
├── docs/
│   ├── Disney_project_WBS.pdf                # Work Breakdown Structure
│   ├── Data_dictionary_template.xlsx         # Field definitions & rules
│   ├── CIS_380_Phase_1.pptx                  # Phase 1 presentation
│   ├── CIS_380_Phase_2.pptx                  # Phase 2 presentation
│   └── Deliverable_3_Final.pptx              # Final presentation
└── README.md
```

---

## UML Artifacts

- **Work Breakdown Structure (WBS)** — 4-level decomposition of all system features
- **Data Dictionary** — field names, data types, constraints, and business rules for every table
- **Entity-Relationship Diagram (ERD)** — normalized relational model for all 7 entities
- **Use Case, Class, and Sequence Diagrams** — full UML coverage across SDLC phases

---

## Key Design Decisions

- **MagicBand integration** connects physical wristband taps to booking, payment, and hotel access in one unified system
- **Real-time queue optimization** uses crowd count and historical wait-time data to reroute guests before lines form
- **Feedback loop** captures per-ride ratings post-visit and feeds into the UI/UX improvement cycle
- **Notification retry system** handles delivery failures gracefully with exponential backoff logic
