# Event Manager

Event Manager is a full-stack web app for publishing events and managing attendance. An organizer sets the date, location, fee, and number of places. Attendees can filter the event catalog, register for an available place, and find their registrations on their profile. Each successful registration reduces the event's remaining slot count by one.

## What each role can do

| Role | Workflow |
| --- | --- |
| Attendee (`USER`) | Sign up, sign in, filter events by category, date, location, or maximum fee, view event details, and register. Request organizer access from the admin access page. |
| Organizer (`ADMIN`) | Create events, upload event images, and edit or delete events they organize. |
| Super administrator (`SUPER_ADMIN`) | Review pending organizer requests and approve or reject them. |

The registration service checks for an existing registration and available slots before recording attendance. The fee is an event listing field. Registration does not collect payment.

## Project layout

| Directory | Responsibility |
| --- | --- |
| `event management frontend/` | React 19 and Vite 6 client. React Router defines the pages, Axios calls the API, and the authentication context supplies the signed-in user's details. |
| `event-management/` | Java 21 and Spring Boot 3.4.4 REST API. Spring Security handles JWT authentication, Spring Data JPA persists records in PostgreSQL, and Cloudinary stores uploaded images. |

For a change to the registration workflow, start with `EventDetailPage.jsx` in the client's `src/pages/` directory and `EventRegistrationService.java` in the backend's `service` package.

## Run locally

Install JDK 21, PostgreSQL, and Node.js 22 with npm. The backend includes a Maven wrapper. The commands below use PowerShell and start from the repository root.

### 1. Create the database

Open a PostgreSQL session as the local account that will run the app and create the database once.

```sql
CREATE DATABASE event_management_db;
```

The default JDBC URL is `jdbc:postgresql://localhost:5432/event_management_db`. Hibernate updates the tables on startup, so the application account needs permission to create and alter tables in the database schema.

### 2. Start the API

In the first PowerShell terminal, enter the backend directory and set the PostgreSQL account that owns the local database. The example uses `postgres`. Run the password prompt **on its own** and wait for the normal PowerShell prompt to return before pasting the next block.

```powershell
cd event-management
$env:SPRING_DATASOURCE_USERNAME = 'postgres'
```

```powershell
$dbPassword = Read-Host 'Local PostgreSQL password' -AsSecureString
```

Use the same password to test the connection and start Spring. If `psql` is outside your PATH, set `$psql` to its full path, for example `C:\Program Files\PostgreSQL\19\bin\psql.exe`.

```powershell
& {
    if ($dbPassword.Length -eq 0) { throw 'Run the password prompt again.' }
    $psql = 'psql'
    $env:PGPASSWORD = [System.Net.NetworkCredential]::new('', $dbPassword).Password
    try {
        & $psql -h localhost -p 5432 -U $env:SPRING_DATASOURCE_USERNAME -d event_management_db -w -c 'SELECT current_database(), current_user;'
        if ($LASTEXITCODE -ne 0) { return }

        $env:SPRING_DATASOURCE_URL = 'jdbc:postgresql://localhost:5432/event_management_db'
        $env:SPRING_DATASOURCE_PASSWORD = $env:PGPASSWORD
        if (!$env:JWT_SECRET) {
            $env:JWT_SECRET = node -e "console.log(require('node:crypto').randomBytes(32).toString('hex'))"
        }
        .\mvnw.cmd spring-boot:run
    } finally {
        Remove-Item Env:PGPASSWORD, Env:SPRING_DATASOURCE_PASSWORD -ErrorAction SilentlyContinue
    }
}
```

The database check prints `event_management_db` and your PostgreSQL username. If it reports a password error, repeat the password prompt and rerun the block. A successful API launch prints **`Started EventManagementApplication`** and leaves the server running on port 8080. Maven can print `BUILD SUCCESS` even after Spring reports a startup failure. Keep this terminal open.

On macOS or Linux, set the same Spring environment variables in your shell and start the API with `sh mvnw spring-boot:run`. Keep a private, stable `JWT_SECRET` across sessions if existing tokens should remain valid.

For image uploads, supply your own Cloudinary values for `cloudinary.cloud-name`, `cloudinary.api-key`, and `cloudinary.api-secret` in your private Spring configuration before starting the API. The multipart file and total request limits are both 10 MB. The supplied `src/main/resources/application.properties` contains credential values. Replace them before sharing or deploying a copy, and rotate any active credentials that have been shared.

### 3. Start the web client

In a second terminal at the repository root, run:

```powershell
cd "event management frontend"
$env:VITE_BACKEND_URL = 'http://localhost:8080'
npm ci
npm run dev -- --port 5173 --strictPort
```

Open [Event Manager](http://localhost:5173). Use the hostname `localhost` and port `5173` because the backend allows that browser origin. The client appends `/api/...` to `VITE_BACKEND_URL`.

## Publish and register for the first event

### Bootstrap the first super administrator

On a fresh local database, sign up at `/signup` with the account you want to use for reviewing organizer requests. Signup creates a `USER` account. As the local database owner, open the query tool for **event_management_db** in pgAdmin or connect to that database with psql. Replace the example email with the exact address you just registered and run this once:

```sql
UPDATE users
SET role = 'SUPER_ADMIN'
WHERE email = 'reviewer@example.com' AND role = 'USER'
RETURNING email, role;
```

Expect one row showing the reviewer's email and `SUPER_ADMIN`. If you get zero rows, check the database, email, and current role. Sign out and sign back in to refresh the role shown by the client.

### Walk through the three roles

1. **Organizer** — Sign up with a second account, sign in, and submit an organizer request at `/admin-access`.
2. **Super administrator** — Sign in as the reviewer and approve the pending request at `/upgrade-requests`.
3. **Organizer** — Sign back in with the approved account and publish an event at `/event/create`. Give it at least one available slot.
4. **Attendee** — Sign in with a third account, open `/events`, select the event, and register. Check the attendee's profile for the registration and the event details for the updated slot count.

## Development commands

| From | Command | Purpose |
| --- | --- | --- |
| Backend | `.\mvnw.cmd test` | Run the Spring application-context test. It uses the configured database. |
| Backend | `.\mvnw.cmd package` | Test and package the application under `target/`. |
| Frontend | `npm run lint` | Run ESLint. |
| Frontend | `npm run build` | Build the client into `dist/`. |

## Known limitation

The edit-profile page calls a separate service at `localhost:5000`, and the included Spring user controller has no matching update endpoint. Profile viewing and event registration use the configured Spring API.
