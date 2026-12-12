# Arena — 3D Basketball Ticket Booking

Arena is a full-stack MERN application that helps basketball fans choose seats with a better understanding of their view of the court. Instead of relying on a flat seating map, users can explore an interactive 3D arena, preview individual seats and reserve tickets after email OTP verification.

The application includes eight simulated fixtures inspired by Indian basketball venues, using a shared procedural 3D arena with 2,240 seats across 36 sections.

## Features

- Interactive 3D arena with section navigation, camera controls and first-person seat previews.
- Four seating tiers: Courtside, Lower Bowl, Club Suites and Upper Level.
- Event selection, seat availability, multiple-seat selection and server-side pricing.
- Six-digit email OTP verification with a five-minute expiry and limited verification attempts.
- Atomic seat reservation in MongoDB to prevent double booking.
- Ticket confirmation, downloadable PDF passes and email delivery through Brevo.
- Booking management and cancellation with seat release.
- Input validation, structured API errors and local development fallback storage.

### User Workflow

1. Select an event and explore the arena.
2. Choose a section, preview a seat and select up to eight available seats.
3. Enter attendee details and request an email OTP.
4. Verify the OTP. The backend checks seat availability and creates the reservation.
5. Download the match pass or manage the booking through My Tickets.

## Technologies Used

| Layer | Technologies |
| --- | --- |
| Frontend | React, TypeScript, Tailwind CSS, Motion |
| 3D rendering | Three.js, WebGL |
| Backend | Node.js, Express.js |
| Database | MongoDB, Mongoose |
| Email and PDF | Brevo Transactional Email API, jsPDF |
| Development and testing | Vite, tsx, Node.js test runner, Code0 VS Code extension |

## Application Architecture

```text
React + Three.js
       |
       | REST API (JSON)
       v
Node.js + Express.js
       |
       v
Service layer (validation, OTP, pricing, reservations)
       |
       +-- Mongoose --> MongoDB
       +-- Local JSON fallback
       +-- Brevo --> OTP and PDF ticket emails
```

```text
server.ts                  # Express application entry point
server/
  config/db.ts             # MongoDB connection
  models/                  # Event, booking and OTP schemas
  routes/api.ts            # REST API endpoints and error handling
  services/                # Booking, OTP, email logic and backend tests
src/
  App.tsx                  # Application state and workflows
  components/              # Arena, navigation, checkout and booking UI
  types/                   # Shared TypeScript interfaces
  utils/                   # 3D geometry, API client, PDF and layout tests
docs/screenshots/          # Application screenshots
```

The backend validates input and calculates prices independently of the frontend. After OTP verification, a conditional MongoDB update reserves seats only if they are still available. Conflicting reservations return HTTP `409 Conflict`. Mongoose stores events, bookings and OTP sessions.

## Setup and Installation

### Prerequisites

- Node.js 22.12+ and npm
- MongoDB Atlas or a local MongoDB instance
- Brevo account and a verified sender for actual email delivery

### 1. Install dependencies

Clone or download the repository, open a terminal in the project directory and run:

```bash
npm install
```

### 2. Configure environment variables

Copy `.env.example` to `.env`.

**Windows PowerShell:**

```powershell
Copy-Item .env.example .env
```

**macOS/Linux:**

```bash
cp .env.example .env
```

Set the following values in `.env`:

| Variable | Purpose |
| --- | --- |
| `PORT` | Server port (default: `3000`) |
| `MONGODB_URI` | MongoDB connection string |
| `MONGODB_DB_NAME` | Database name, e.g. `basketball_ticket_booking` |
| `BREVO_API_KEY` | Brevo API key for transactional email |
| `SMTP_FROM` | Sender address verified in Brevo |
| `OTP_SECRET` | Strong random secret used to hash OTPs |

Do not commit `.env`, real credentials or runtime booking data to GitHub.

### 3. Run the application

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

To build and run the application in production mode locally:

```bash
npm run build
```

**Windows PowerShell:**

```powershell
$env:NODE_ENV = "production"
npx tsx server.ts
```

**macOS/Linux:**

```bash
NODE_ENV=production npx tsx server.ts
```

Check [http://localhost:3000/api/health](http://localhost:3000/api/health) to confirm that `database` is `mongodb` and `emailTransport` is `brevo` when both services are configured.

For local demonstrations, the application can use JSON storage without MongoDB and preview OTPs without Brevo. Configure both services for the full MERN and email workflow.

## Screenshots

| Arena overview | Section view |
| --- | --- |
| ![3D arena overview](docs/screenshots/overview.png) | ![Section view](docs/screenshots/section-view.png) |

**Seat preview and ticket checkout**

![Seat preview and ticket checkout](docs/screenshots/ticket-booking.png)

## Testing and Debugging

Automated tests are included in `src/utils/arenaLayout.test.ts` and `server/services/arenaService.test.ts`.

They cover seat layout and availability, input validation, pricing, Mongoose schema validation, OTP expiry, booking conflicts, API booking and cancellation workflows, and mocked email delivery.

Run the tests using an isolated local data file to avoid modifying existing booking records:

**Windows PowerShell:**

```powershell
$env:ARENA_DB_FILE = Join-Path $env:TEMP ("arena-test-" + [guid]::NewGuid() + ".json")
npx tsx --test src/utils/arenaLayout.test.ts server/services/arenaService.test.ts
Remove-Item Env:ARENA_DB_FILE
```

**macOS/Linux:**

```bash
ARENA_DB_FILE="$(mktemp -d)/arena-test.json" npx tsx --test src/utils/arenaLayout.test.ts server/services/arenaService.test.ts
```

Run the TypeScript check and verify the frontend build:

```bash
npm run lint
npm run build
```

The automated backend tests use local fallback storage and mocked email requests. Live MongoDB persistence, concurrent reservations and actual Brevo email delivery should also be checked manually using a dedicated test database and test email addresses.

## Known Limitations

- Events and arena geometry are simulated; the 3D seat previews are not surveyed representations of the actual venues.
- Payments are simulated. No live payment gateway is integrated.
- Booking management does not yet enforce customer-level authorization; the application is a prototype and should not be used with real customer data.
- The local JSON fallback is intended for single-process demonstrations and does not synchronize records with MongoDB.
- Preview OTP mode is intended for local testing; production use requires stricter authentication and rate limiting.
- Seat availability is refreshed during booking workflows rather than continuously across all clients.

## AI Development Experience — Code0

The [Code0 VS Code extension](https://marketplace.visualstudio.com/items?itemName=frigga.code0) assisted with four development activities. The following describes its contribution, my independent verification and the outcome.

| Development activity | How Code0 helped | Independent verification | Outcome |
| --- | --- | --- | --- |
| 3D arena geometry (`arenaLayout.ts`, `arena3DBuilder.ts`) | Suggested stadium perimeter geometry, seating coordinates and roof structure. | Ran layout tests for seat IDs, section structure and availability; visually inspected the arena and seat previews. | Procedural 3D arena with 36 sections and 2,240 seats. |
| Rendering and camera controls (`ArenaViewport3D.tsx`) | Helped optimize seat rendering using instanced meshes and restrict raycasting to the active section. | Checked browser console output, seat hover behavior and camera transitions. | More efficient rendering and responsive seat navigation. |
| Backend APIs and MongoDB (`arenaService.ts`, `api.ts`) | Assisted with Mongoose schemas, atomic seat conflict checks and structured API errors. | Ran backend validation and pricing tests and exercised booking and cancellation workflows through the UI. | Validated reservations, conflict handling and seat release on cancellation. |
| Checkout and ticket management (`TicketBookingCard.tsx`, `HudOverlay.tsx`, `BookingDrawer.tsx`) | Assisted with checkout layout, navigation and ticket management components. | Checked form validation, accessibility snapshots, event switching, booking persistence and cancellation in the browser. | Integrated ticket checkout and booking management workflow. |
