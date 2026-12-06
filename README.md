# **Name and Matric No of the group members**

| Name | Matric number | Contribution |
|---|---|---|
| AFRINA MUHAINI BINTI KAMARUL AZIAN | 2511932 | Member 1 |
| NURIN SYUHADAH BINTI KHAIRUDIN | 2412808 | Member 2 |
| SITI NOORAISYAH BINTI KAMARRUDIN | 2410500 | Member 3 |

# **Title of the project**
- ClubConnect: Club Event Registration System

# **Introduction** 
University clubs organize workshops, academic talks, volunteer programmes and recreational activities. When event announcements and registrations are distributed across separate messages, forms and spreadsheets, students may struggle to discover suitable activities and organizers may have difficulty monitoring capacity, participant lists and attendance. ClubConnect provides a centralized Laravel web application for discovering, organizing and joining campus activities. The project is intended for beneficial, Shariah-compliant university events.

# **Objectives**
1. Develop a centralized platform for publishing and discovering campus events.
2. Implement Laravel MVC, routes, Eloquent models and CRUD operations.
3. Provide authenticated, role-based access for administrators, organizers and students.
4. Manage registrations, prevent duplicates and enforce event capacity.
5. Support participant attendance, club/category administration and role-scoped reporting.
6. Provide a responsive interface with local graphics, poster previews and accessible instructional media.

# **Features and functionalities**
### 1. User Management
- Students can create an account and log in to the system.
- Users can access features based on their assigned roles.

### 2. Event Management
- Students can view available club events.
- Students can search for events by event name or club.
- Students can view event details such as date, time, venue and description.
- Club committees can create, update and delete events.

### 3. Event Registration
- Students can register for available events.
- Students can view their registered events.
- Students can cancel their event registrations.
- The system checks event capacity to prevent over-registration.

### 4. Registration Management
- Club committees can view registered participants.
- Club committees can manage registration status.
- The system stores registration records in the database.

### 5. Club Management
- Users can view club information.
- Admins can manage club information and user accounts.

# **ERD with relationship**
![Club Event Registration System ERD](ERD.drawio.png)
# **Sequence diagram**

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

Models: User, Event, Registration, Club, Category. Views reside in resources/views (auth, events, admin, reports, layouts and dashboard). Routes are in routes/web.php. Static media is served locally from public. MySQL stores records, while event poster files reside on the public disk. File sessions are used in the user's reported local configuration. Roles are enforced in controllers/model helpers as well as navigation visibility.

The latest supplied routes define 27 application routes; the previous local route count including three framework routes was expected to be 30. No new routes or migrations are needed for documentation. Reports exclude pending from the attendance rate denominator and show N/A when no attendance is marked. Catalog names are validated and associated by string rather than foreign-key IDs.
