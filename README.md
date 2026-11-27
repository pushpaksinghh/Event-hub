# EventHub - Spring Boot Edition

Full stack event management app. Users browse and register for events; admins create, edit and delete events and see all users and attendees.

| Layer | Technology |
|---|---|
| Frontend | React (Vite), React Router, Axios |
| Backend | **Spring Boot 3.5 (Java 17)**, Spring Web, Spring Security, Bean Validation |
| Database | MongoDB (Spring Data MongoDB) |
| Auth | JWT (jjwt, HS256) + BCrypt password hashing |
| Authorization | Role-based access control (RBAC): `user` and `admin` |

The REST API is identical to the earlier Node/Express version, so the React client works without changes.

## Folder structure
```
eventhub-springboot/
  client/                          React app (port 5173)
  server/                          Spring Boot API (port 5000)
    pom.xml
    Dockerfile                     for deployment (Render)
    src/main/resources/application.properties
    src/main/java/com/eventhub/
      EventHubApplication.java     entry point
      config/      SecurityConfig (JWT + RBAC rules + CORS), AdminSeeder (auto-creates admin)
      security/    JwtService (create/verify token), JwtAuthFilter (reads Bearer token)
      controller/  AuthController, EventController, UserController, HealthController
      service/     AuthService, EventService, UserService  (business logic)
      repository/  UserRepository, EventRepository
      model/       User, Event, Roles
      dto/         request and response objects, ApiResponses
      exception/   ApiException, GlobalExceptionHandler (all errors as {success:false, message})
```

## Run locally (Windows)

Needed once: **JDK 17 or newer**, **Maven 3.9+** (or open `server` in IntelliJ / VS Code Java and run `EventHubApplication`), **Node.js 18+**, and **MongoDB** running locally (or an Atlas string).

Check: `java -version`, `mvn -v`, `node -v`.

**Terminal 1 - backend**
```
cd server
mvn spring-boot:run
```
First run downloads dependencies (a few minutes). Success looks like `Admin created: admin@eventhub.com` and `Started EventHubApplication`.
The admin account is created **automatically** at startup, so there is no separate seed command.

**Terminal 2 - frontend**
```
cd client
copy .env.example .env
npm install
npm run dev
```
Open **http://localhost:5173**

| | |
|---|---|
| Backend | http://localhost:5000 (shows `EventHub API running`) |
| Frontend | http://localhost:5173 |
| Admin login | `admin@eventhub.com` / `Admin@12345` |

Run again later: just `mvn spring-boot:run` in `server` and `npm run dev` in `client` (backend first).

## Configuration
Everything has a working default in `application.properties`. Override with environment variables only when needed.

| Variable | Default | Meaning |
|---|---|---|
| PORT | 5000 | Server port |
| MONGO_URI | mongodb://127.0.0.1:27017/eventhub_springboot | MongoDB connection |
| JWT_SECRET | change_this_to_a_long_random_string | Token signing secret (change in production) |
| JWT_EXPIRES_DAYS | 7 | Token validity |
| CLIENT_URL | http://localhost:5173 | Allowed frontend origin(s), comma separated (CORS) |
| ADMIN_EMAIL / ADMIN_PASSWORD / ADMIN_NAME | admin@eventhub.com / Admin@12345 / Admin | First admin account |

PowerShell example: `$env:MONGO_URI="mongodb+srv://..."; mvn spring-boot:run`

## REST API

| Method | Endpoint | Access | Purpose |
|---|---|---|---|
| POST | /api/auth/register | Public | Create user account |
| POST | /api/auth/login | Public | Login, returns JWT |
| GET | /api/auth/me | Logged in | Current user |
| GET | /api/events?q= | Public | List / search events |
| GET | /api/events/{id} | Public | One event |
| GET | /api/events/my | Logged in | My registrations |
| POST | /api/events/{id}/register | Logged in | Register for event |
| DELETE | /api/events/{id}/register | Logged in | Cancel registration |
| POST | /api/events | Admin | Create event |
| PUT | /api/events/{id} | Admin | Update event |
| DELETE | /api/events/{id} | Admin | Delete event |
| GET | /api/events/{id}/attendees | Admin | Attendees of an event |
| GET | /api/users?q= | Admin | All registered users |

Send the token as `Authorization: Bearer <token>`. Errors look like `{"success": false, "message": "..."}` with status 400 / 401 / 403 / 404.

## How security works (viva points)
1. `POST /api/auth/login` checks the BCrypt password hash and returns a signed JWT (subject = user id).
2. `JwtAuthFilter` runs before every request, verifies the token and loads the user.
3. `SecurityConfig` holds the RBAC rules: `/api/events` writes and `/api/users` need `hasRole("ADMIN")`, other private routes need login, reads are public.
4. Public signup can only create role `user`. The admin is created by `AdminSeeder` from configuration.
5. Seat limit uses one atomic MongoDB `findAndModify`, so two people cannot take the last seat at the same time.
6. Search text is escaped (`Pattern.quote`), validation uses Jakarta Bean Validation, and one `GlobalExceptionHandler` formats every error.

## Deploy (free)

1. **Database - MongoDB Atlas:** free M0 cluster, create a user, Network Access `0.0.0.0/0`, copy the connection string (add `/eventhub` before the `?`).
2. **Backend - Render:** New - Web Service - connect the GitHub repo.
   - Root Directory: `server` - Runtime: **Docker** (uses the included Dockerfile)
   - Environment: `MONGO_URI`, `JWT_SECRET` (long random text), `ADMIN_PASSWORD`, `CLIENT_URL` (set after step 3)
   - Test: open the Render URL, it shows `EventHub API running`. The admin is created automatically on first start.
3. **Frontend - Vercel:** import the repo, Root Directory `client`, environment variable `VITE_API_URL = https://<your-render-app>.onrender.com/api`, Deploy.
4. Set `CLIENT_URL` on Render to the Vercel URL (https, no trailing slash) and let it redeploy.

Render free instances sleep when idle, so the first request after a break can take about a minute (Java also starts slower than Node). Open the backend link before a demo.

## Git
```
git init
git add .
git commit -m "EventHub Spring Boot full stack project"
git branch -M main
git remote add origin https://github.com/<your-username>/eventhub.git
git push -u origin main
```
