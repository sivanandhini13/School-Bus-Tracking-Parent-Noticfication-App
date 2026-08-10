# Problem Statement

## 1. Title
School Bus Tracking & Parents Notification App

## 2. Domain
Education / Transportation / Real-Time Tracking

## 3. Who is the user?

### 1. Parent
- Views the current location of the school bus.
- Receives notifications about bus arrival and delays.
- Views the assigned bus and pickup point.
- Tracks the child's bus journey.

### 2. Driver
- Logs into the application.
- Starts and ends the bus trip.
- Shares the current bus location.
- Updates the trip status.
- Reports delays or emergency situations.

### 3. School Admin
- Manages students, parents, drivers and buses.
- Assigns students to buses and pickup points.
- Manages bus routes and schedules.
- Monitors active bus trips.
- Sends important notifications to parents.

## 4. What problem are we solving?

Parents often do not know the exact location of their child's school bus
or the expected arrival time at the pickup point.

They may have to wait outside for a long time or repeatedly contact the
school or bus driver to know the bus status.

The proposed system provides a centralized school bus tracking platform
where parents can view the real-time location of the assigned school bus
and receive notifications about bus arrival, delays and trip status.

Real-life example:

A parent is waiting for their child at the pickup point. Instead of
calling the driver or school, the parent can open the application and
check the current bus location and receive a notification when the bus
is approaching the pickup point.

## 5. Proposed Solution

The application will provide a real-time school bus tracking and
parent notification system.

### Main Features

- Parent registration and login
- Driver login
- Admin login
- Student management
- Bus management
- Driver management
- Route and pickup point management
- Real-time bus location tracking
- Bus trip start and end
- Estimated arrival time
- Parent notifications
- Bus delay notifications
- Pickup point notifications
- Emergency/incident reporting
- Trip history
- Admin dashboard

The system will use GPS location data from the driver's device to update
the bus location. Parents can view the bus location and receive
notifications based on the bus's route and pickup point.

## 6. Core Entities / Database Tables

1. Users
2. Parents
3. Students
4. Drivers
5. Buses
6. Routes
7. PickupPoints
8. BusTrips
9. StudentBusAssignments
10. Notifications
11. BusLocationHistory
12. EmergencyReports

### Important Relationships

- One Parent can have multiple Students.
- One Driver can be assigned to a Bus.
- One Bus can operate on multiple Routes.
- One Route can contain multiple Pickup Points.
- Students can be assigned to a Bus.
- One Bus can have multiple Bus Trips.
- One Bus Trip can have multiple Location History records.
- Parents can receive multiple Notifications.
- Drivers can create Emergency Reports.

## 7. User Roles & Permissions

### Admin
- Manage parents and students
- Manage drivers and buses
- Create and manage routes
- Assign students to buses
- Monitor active bus trips
- View bus location
- Send notifications
- Manage emergency reports

### Parent
- Register/Login
- View assigned bus
- Track bus location
- View route and pickup point
- Receive notifications
- View estimated arrival information
- View trip history
- Receive emergency/delay alerts

### Driver
- Login
- Start/end bus trip
- Share bus location
- View assigned route
- Update trip status
- Report delays
- Report emergency incidents

## 8. Success Criteria

- A parent should be able to log in and view the assigned school bus.
- The parent should be able to view the current bus location.
- The system should update bus location periodically during an active trip.
- Parents should receive notifications when the bus is approaching
  the pickup point.
- Parents should receive notifications about significant delays.
- Admin should be able to assign students to buses and routes.
- Drivers should be able to start and end bus trips.
- The system should maintain bus location/trip history.
- The system should support at least 5 relational database tables.
- The system should provide at least 2 different user roles.

## 9. Out of Scope

The following features will NOT be built in the initial version:

- Autonomous bus control
- Payment processing
- School fee management
- Video surveillance inside the bus
- Online bus ticket booking
- Full transportation management for public buses
- Hardware-based GPS device manufacturing

These features may be considered for future development.

## 10. Chosen Track

Java (Spring Boot) + MySQL + React.js

Third-Party Integration:
Google Maps API / Map Service API

Future AI Feature:
AI-based bus arrival time prediction and delay prediction.
