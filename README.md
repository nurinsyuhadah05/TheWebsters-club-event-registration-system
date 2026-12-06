# **Name and Matric No of the group members**

| Name | Matric number | Contribution |
|---|---|---|
| AFRINA MUHAINI BINTI KAMARUL AZIAN | 2511932 | Member 1 |
| NURIN SYUHADAH BINTI KHAIRUDIN | 2412808 | Member 2 |
| SITI NOORAISYAH BINTI KAMARRUDIN | 2410500 | Member 3 |

# **Title of the project**
- ClubConnect: Club Event Registration System

# **Introduction** 
University clubs organize workshops, academic talks, volunteer programmes and recreational activities. When event announcements and registrations are distributed across separate messages, forms and spreadsheets, students may struggle to discover suitable activities and organizer may have difficulty monitoring capacity, participant lists and attendance. ClubConnect provides a centralized Laravel web application for discovering, organizing and joining campus activities. The project is intended for beneficial, Shariah-compliant university events.

# **Objectives**
1. Develop a centralized platform for publishing and discovering campus events.
2. Implement Laravel MVC, routes, Eloquent models and CRUD operations.
3. Provide authenticated, role-based access for administrators, organizer and students.
4. Manage registrations, prevent duplicates and enforce event capacity.
5. Support participant attendance, club/category administration and role-scoped reporting.
6. Provide a responsive interface with local graphics, poster previews and accessible instructional media.

## Project Scope

ClubConnect is a web-based Club Event Registration System designed to simplify the management and registration of university club events. The system provides a centralized platform for students, club organizers and administrators.

### In Scope

- User registration, login and logout.
- Role-based access control for students, organizers and administrators.
- Event creation, viewing, updating and deletion.
- Online event registration and cancellation.
- Event searching and filtering by club and category.
- Event capacity management and duplicate registration prevention.
- Participant and attendance management.
- Club and category management.
- Dashboard, statistical reports and CSV export.
- Event poster uploads and multimedia content.
- Responsive web interface for desktop and mobile devices.

### Out of Scope

- Online payment and ticket purchasing.
- QR code-based attendance tracking.
- Dedicated Android and iOS applications.
- Integration with external university management systems.
- Automated email and SMS notifications.

### Target Users

| User | Responsibility |
| --- | --- |
| Student | Browse events, register and manage personal registrations. |
| Organizer | Create events, manage participants and record attendance. |
| Administrator | Manage users, clubs, categories, events and system reports. |

# **Features and functionalities**
### 1. User Management
- Students can create an account and log in to the system.
- Users can access features based on their assigned roles.

### 2. Event Management
- Students can view available club events.
- Students can search for events by event name or club.
- Students can view event details such as date, time, venue and description.
- Club committee can create, update and delete events.

### 3. Event Registration
- Students can register for available events.
- Students can view their registered events.
- Students can cancel their event registrations.
- The system checks event capacity to prevent over-registration.

### 4. Registration Management
- Club committee can view registered participants.
- Club committee can manage registration status.
- The system stores registration records in the database.

### 5. Attendance Management
- Club committees can record participant attendance.
- Club committees can update attendance status.
- The system tracks participant attendance for registered events.

### 6. Club Management
- Users can view club information.
- Admins can manage club information and user accounts.
- Admins can manage event categories.

# **ERD with relationship**
![Club Event Registration System ERD](ERD.drawio.png)

## System Overview

ClubConnect is a web-based Club Event Registration System developed using the Laravel framework. The system provides a centralized platform for university students to discover and register for club events.

The system supports three main types of users:

- **Students:** Can register an account, log in, browse available events, view event details, register for events and cancel their registrations.
- **Club Committee:** Can create, update and delete events, view registered participants and manage registration status.
- **Administrators:** Can manage user accounts, manage clubs and monitor all events.

ClubConnect uses the Model-View-Controller (MVC) architecture. Laravel handles application processing, Blade displays web pages and MySQL stores user, event, club and registration information.

## User Interaction Flow

### 1. Student Flow
1. Register an account or Login.
2. Access Student Dashboard.
3. Browse and Search Events.
4. View Event Details.
5. Register for an Event.
6. View My Registrations or Cancel Registration.

### 2. Club Committee Flow
1. Login to the System.
2. Access Committee Dashboard.
3. Create, Edit or Delete Events.
4. View Registered Participants.
5. Manage Registration Status and Attendance.

### 3. Admin Flow
1. Login to the System.
2. Access Admin Dashboard.
3. View and Manage User Accounts.
4. Manage Clubs.
5. Monitor All Events.

## Sequence Diagram

### Student Event Registration

```mermaid
sequenceDiagram
    actor Student
    participant Browser
    participant Laravel
    participant RC as RegistrationController
    participant EM as Event Model
    participant RM as Registration Model
    participant DB as MySQL Database

    Student->>Browser: Login and view events
    Browser->>Laravel: Request event list
    Laravel-->>Browser: Display available events

    Student->>Browser: Select event and click Register
    Browser->>RC: Send registration request

    RC->>EM: Check event capacity
    EM->>DB: Retrieve event information
    DB-->>EM: Return event details
    EM-->>RC: Return capacity information

    RC->>RM: Check existing registration
    RM->>DB: Check student registration
    DB-->>RM: Return registration result
    RM-->>RC: Return result

    alt Event available and no duplicate
        RC->>RM: Create registration
        RM->>DB: Save registration
        DB-->>RM: Registration saved
        RM-->>RC: Success
        RC-->>Browser: Registration successful
    else Event full or duplicate
        RC-->>Browser: Display error message
    end

    Browser-->>Student: Show registration result
```

## How the System Works

ClubConnect operates using the Model-View-Controller (MVC) architecture.

1. **User Interaction:** Users access ClubConnect through a web browser and perform actions such as logging in, browsing events or registering for events.

2. **Routing:** Laravel routes receive user requests and direct them to the appropriate controllers.

3. **Controller Processing:** Controllers handle application logic, validate user input and process requests based on the user's role.

4. **Model and Database:** Eloquent models interact with the MySQL database to retrieve, insert, update or delete information.

5. **View Response:** Laravel returns the appropriate Blade view to display information, success messages or error messages to the user.

## MVC architecture


```mermaid
flowchart TD
    U[Guest / Student / Organizer / Admin] --> B[Browser: Blade HTML CSS JavaScript]
    B --> R[Laravel web routes]
    R --> M[Web middleware: session CSRF guest auth throttle where configured]
    M --> C[Controllers: request validation and role checks]
    C --> E[Eloquent models]
    E <--> D[(MySQL database)]
    C <--> S[Public disk: event posters]
    C --> V[Blade views / redirects / CSV response]
    V --> B
    B --> A[Local CSS JS video captions and poster assets]
```

| Controller | Responsibility |
|---|---|
| AuthController | Register, login, logout; session regeneration and password hashing |
| EventController | Browse/filter events, details, CRUD, poster storage, catalog validation |
| DashboardController | Personal dashboard, joined and hosted events |
| RegistrationController | Register and cancel, capacity and duplicate checks, pending-only cancellation |
| AdminController | User role management and system events |
| ParticipantController | Participant lists and attendance updates |
| CatalogController | Admin club and category CRUD |
| ReportController | Role-scoped statistics, date filtering and CSV export |

Models: User, Event, Registration, Club, Category. Views reside in resources/views (auth, events, admin, reports, layouts and dashboard). Routes are in routes/web.php. Static media is served locally from public. MySQL stores records, while event poster files reside on the public disk. Roles are enforced in controllers/model helpers as well as navigation visibility.

No new routes or migrations are needed for documentation. Reports exclude pending from the attendance rate denominator and show N/A when no attendance is marked. Catalog names are validated and associated by string rather than foreign-key IDs.
