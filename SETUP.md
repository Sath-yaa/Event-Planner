# Event Planner Application

A full-stack Next.js application for planning and managing events with guests, tasks, and budgets.

## Features

- **User Authentication** - Register and login with secure password hashing
- **Event Management** - Create, view, update, and delete events
- **Guest Management** - Add guests, track RSVP status
- **Task Tracking** - Create and manage event tasks with completion status
- **Budget Planning** - Track event expenses with automatic total calculation
- **Responsive Design** - Works on desktop, tablet, and mobile devices
- **Session-based Authentication** - Secure iron-session integration

## Tech Stack

- **Framework**: Next.js 16 (App Router)
- **Language**: TypeScript
- **Database**: SQLite with Prisma ORM
- **Authentication**: iron-session with bcryptjs
- **Styling**: Tailwind CSS
- **UI Components**: React with custom components

## Project Structure

```
/app
  /login              → Login page
  /register           → Register page
  /dashboard          → All events dashboard
  /events
    /new              → Create event form
    /[id]             → Event detail page with tabs
  /api
    /auth
      /login          → Login endpoint
      /register       → Register endpoint
      /logout         → Logout endpoint
    /events           → CRUD operations for events
    /events/[id]      → Single event operations
    /guests           → Add guests endpoint
    /guests/[id]      → Update RSVP, delete guest
    /tasks            → Add tasks endpoint
    /tasks/[id]       → Toggle task status, delete task
    /budgets          → Add budget endpoint
    /budgets/[id]     → Delete budget endpoint

/lib
  prisma.ts           → Prisma client instance
  session.ts          → Iron-session configuration

/prisma
  schema.prisma       → Database schema
```

## Setup Instructions

### 1. Install Dependencies

```bash
npm install
```

### 2. Environment Configuration

Create a `.env.local` file based on `.env.example`:

```bash
cp .env.example .env.local
```

Update `.env.local` with your configuration:

```
SESSION_SECRET=your-very-secure-secret-key-at-least-32-characters!!!
NODE_ENV=development
DATABASE_URL=file:./prisma/dev.db
```

### 3. Set Up Database

Initialize Prisma and create the database:

```bash
npx prisma migrate dev --name init
```

This will:
- Create the SQLite database
- Run all migrations
- Generate Prisma client

### 4. Run Development Server

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

The app will automatically redirect you to login page if not authenticated.

## Available Routes

### Authentication
- `GET / /` - Redirects to dashboard (or login if not authenticated)
- `POST /api/auth/register` - Register new user
- `POST /api/auth/login` - Login user
- `POST /api/auth/logout` - Logout user

### Pages
- `/login` - User login
- `/register` - User registration
- `/dashboard` - View all user events
- `/events/new` - Create new event
- `/events/[id]` - View event details with tabs for guests, tasks, and budgets

### API Endpoints
- `GET /api/events` - Get all user events
- `POST /api/events` - Create new event
- `GET /api/events/[id]` - Get event details
- `PUT /api/events/[id]` - Update event
- `DELETE /api/events/[id]` - Delete event
- `POST /api/guests` - Add guest to event
- `PATCH /api/guests/[id]` - Update guest RSVP status
- `DELETE /api/guests/[id]` - Remove guest
- `POST /api/tasks` - Add task to event
- `PATCH /api/tasks/[id]` - Toggle task completion status
- `DELETE /api/tasks/[id]` - Delete task
- `POST /api/budgets` - Add budget item
- `DELETE /api/budgets/[id]` - Delete budget item

## Database Schema

### User
- `id` - Auto-incremented primary key
- `email` - Unique user email
- `password` - Hashed password
- `events` - Relation to Event

### Event
- `id` - Auto-incremented primary key
- `title` - Event title
- `date` - Event date and time
- `location` - Event location (optional)
- `userId` - Foreign key to User
- `user` - Relation to User
- `guests` - Relation to Guest[]
- `tasks` - Relation to Task[]
- `budgets` - Relation to Budget[]

### Guest
- `id` - Auto-incremented primary key
- `name` - Guest name
- `email` - Guest email
- `rsvp` - RSVP status (PENDING, ACCEPTED, DECLINED)
- `eventId` - Foreign key to Event
- `event` - Relation to Event

### Task
- `id` - Auto-incremented primary key
- `title` - Task title
- `done` - Completion status
- `eventId` - Foreign key to Event
- `event` - Relation to Event

### Budget
- `id` - Auto-incremented primary key
- `label` - Budget item label
- `amount` - Budget amount
- `eventId` - Foreign key to Event
- `event` - Relation to Event

## Scripts

- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm start` - Start production server
- `npm run lint` - Run ESLint

## Security Features

- Password hashing with bcryptjs (10 rounds)
- HTTP-only session cookies
- User authorization checks on all API routes
- Cascade deletion for event-related data
- Session-based authentication with iron-session

## Environment Variables

| Variable | Description | Required |
|----------|-------------|----------|
| `SESSION_SECRET` | Secret key for session encryption (min 32 chars) | Yes |
| `NODE_ENV` | Environment (development/production) | Yes |
| `DATABASE_URL` | Database connection URL | Yes |

## Development Notes

- The app uses Prisma ORM for database management
- Authentication is session-based using iron-session
- All dates are stored as ISO strings
- The UI uses Tailwind CSS for styling
- The app automatically protects routes via middleware

## Troubleshooting

### Database Issues
If you encounter database issues:
```bash
npx prisma db push
npx prisma generate
```

### Session Issues
Make sure `SESSION_SECRET` in `.env.local` is at least 32 characters long and unique for production.

### Build Errors
If you encounter TypeScript errors during build:
```bash
npx tsc --noEmit
```

## Future Enhancements

- Event sharing and collaboration
- Email notifications for RSVP
- Event templates
- Draft events
- Event categories/tags
- File uploads for event documents
- Guest dietary restrictions
- Payment integration for ticket pricing
- QR codes for event check-in
