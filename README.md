# BloodLink --- Blood Donor & Emergency Request Management System

BloodLink is a web-based system for registering blood donors, finding
available donors, creating emergency blood requests, recording donor
responses, and maintaining donation history. The proposed architecture
uses Laravel 12 as a REST API backend, React as the frontend, and MySQL
as the relational database.

## Technology Stack

-   **Backend:** Laravel 12 (REST API)
-   **Frontend:** React + Vite
-   **Database:** MySQL
-   **Authentication:** Laravel Sanctum
-   **HTTP client:** Axios
-   **UI:** Bootstrap 5 (or another consistent React UI library)
-   **Notifications:** Laravel database notifications; SMS provider
    integration is configurable

## Core Features

1.  User registration, login, logout, and role-based access (Admin,
    Donor, Requester).
2.  Donor profile management, blood group, location, last donation date,
    and availability.
3.  Donor search by blood group, district, upazila, and availability.
4.  Emergency blood request creation and status tracking.
5.  Donor accept / decline responses to requests.
6.  Donation records and donor donation history.
7.  In-app notifications and an SMS delivery log.
8.  Admin dashboard, user moderation, request oversight, and reports.

## Roles

  -----------------------------------------------------------------------
  Role                                Main permissions
  ----------------------------------- -----------------------------------
  Admin                               Manage users, verify donors,
                                      oversee requests, manage reference
                                      data, view reports

  Donor                               Manage donor profile and
                                      availability, search requests,
                                      respond to requests, view own
                                      donation history

  Requester                           Search donors, create and track own
                                      emergency requests
  -----------------------------------------------------------------------

## Project Structure

``` text
BloodLink/
├── backend/                 # Laravel 12 API
│   ├── app/
│   ├── routes/api.php
│   ├── database/
│   └── .env
├── frontend/                # React + Vite
│   ├── src/
│   │   ├── assets/
│   │   ├── components/
│   │   ├── layouts/
│   │   ├── pages/
│   │   ├── services/
│   │   ├── context/
│   │   └── hooks/
│   └── package.json
├── docs/
│   └── bloodlink_erd.png
└── README.md
```

## Database Design

Database name suggestion: `blood_donor_db`

The initial design contains **12 tables**:

  Table                       Purpose
  --------------------------- ---------------------------------------------
  `roles`                     Application roles
  `users`                     Shared user accounts and login credentials
  `blood_groups`              Eight supported blood groups
  `districts`                 District reference data
  `upazilas`                  Upazila reference data
  `donor_profiles`            Donor-specific information and availability
  `emergency_requests`        Emergency blood requests
  `donor_request_responses`   Donor responses to requests
  `donation_centers`          Hospitals and donation centers
  `donations`                 Donation history
  `notifications`             In-app notifications
  `sms_logs`                  SMS delivery log

### Entity Relationship Diagram

![BloodLink ERD](docs/bloodlink_erd.png)

> The ERD is the initial logical design. Confirm field types, indexes,
> delete rules, and constraints in Laravel migrations before
> implementation. `donor_profiles.user_id` should be unique so one
> account has at most one donor profile. `donor_request_responses`
> should have a unique composite index on (`request_id`, `donor_id`).

## Suggested API Routes

All API routes are prefixed with `/api`.

  --------------------------------------------------------------------------------------------------------
  Area                                Endpoints
  ----------------------------------- --------------------------------------------------------------------
  Authentication                      `POST /register`, `POST /login`, `POST /logout`, `GET /me`

  Donor profile                       `GET/PUT /donor/profile`, `PATCH /donor/availability`

  Donor search                        `GET /donors?blood_group_id=&district_id=&upazila_id=&available=1`

  Emergency requests                  `GET/POST /requests`, `GET/PUT /requests/<built-in function id>`,
                                      `PATCH /requests/<built-in function id>/status`

  Donor responses                     `POST /requests/<built-in function id>/responses`,
                                      `GET /requests/<built-in function id>/responses`

  Donations                           `GET/POST /donations`, `GET /donations/<built-in function id>`

  Admin                               `GET /admin/dashboard`, admin user/request management, reports

  Notifications                       `GET /notifications`, `PATCH /notifications/{id}/read`
  --------------------------------------------------------------------------------------------------------

## Local Development Setup

### 1. Clone the repository

``` bash
git clone <YOUR_GITHUB_REPOSITORY_URL>
cd BloodLink
```

### 2. Backend setup

``` bash
cd backend
composer install
copy .env.example .env
php artisan key:generate
```

Create a MySQL database named `blood_donor_db`, then update the database
settings in `backend/.env`:

``` env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=blood_donor_db
DB_USERNAME=root
DB_PASSWORD=
```

Install and configure Laravel Sanctum as required by the Laravel 12
application setup, then run:

``` bash
php artisan migrate
php artisan serve
```

### 3. Frontend setup

Open a second terminal:

``` bash
cd frontend
npm install
npm run dev
```

Configure the frontend API base URL (for example, in a Vite environment
variable):

``` env
VITE_API_BASE_URL=http://127.0.0.1:8000/api
```

For cookie-based Sanctum SPA authentication, configure the stateful
domains, CORS credentials, and Axios `withCredentials` / `withXSRFToken`
settings consistently. Do not store session cookies or secrets in source
control.

## Suggested Development Phases

1.  Repository and Laravel / React setup.
2.  Database migrations, models, seeders, and ERD validation.
3.  Authentication and role-based authorization.
4.  Donor profile and availability management.
5.  Donor search and filtering.
6.  Emergency request workflow and donor responses.
7.  Donation history and donation centers.
8.  Notifications and SMS provider integration.
9.  Admin dashboard, reports, testing, and deployment.

## Important Business Rules and Safety

-   Only donors marked available should appear in the default donor
    search.
-   Do not expose a donor's private phone number or exact address
    publicly. Use consent-based contact reveal or an in-app contact
    workflow.
-   Validate request ownership and role permissions on the backend;
    frontend route guards are not security controls.
-   Prevent duplicate donor responses with a database unique constraint.
-   Track request status changes and donation confirmations carefully.
-   Donor eligibility and safe donation timing must be determined using
    current guidance from qualified healthcare professionals. The
    application is an information and coordination tool, not a medical
    eligibility decision system.
-   Store SMS provider credentials in environment variables. Log
    delivery status without exposing secrets.
-   Add rate limits to authentication, donor search, and emergency
    request endpoints.

## Future Enhancements

-   Email and SMS provider integration.
-   OTP verification for phone numbers.
-   Donor verification workflow.
-   Map-based donor discovery with explicit privacy controls.
-   Audit logs and advanced analytics.
-   Automated tests and deployment pipeline.

## License

Add the license selected for your project before public distribution.
