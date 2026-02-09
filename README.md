# Tours and Travels

This is a full-stack tour and travel booking application that allows users to search for and book flights, hotels, and holiday packages. It also has an admin panel for managing the content of the website.

## Tech Stack

### Frontend

- **Framework:** React with Vite
- **Language:** TypeScript
- **UI:** Shadcn UI
- **Styling:** Tailwind CSS
- **Routing:** React Router
- **State Management & Data Fetching:** React Query & Axios
- **Forms:** React Hook Form with Zod resolver
- **Icons:** Lucide React

### Backend

- **Framework:** Express.js
- **Language:** TypeScript
- **Database:** PostgreSQL
- **Authentication:** JWT (JSON Web Tokens)
- **Validation:** Zod
- **Migrations:** Custom-built migration runner

## Getting Started

### Prerequisites

- Node.js
- npm
- PostgreSQL

### Installation

**Backend:**

1. Navigate to the `Backend` directory:
   ```bash
   cd Backend
   ```
2. Install dependencies:
   ```bash
   npm install
   ```
3. Create a `.env` file from the `.env.example` and add your database credentials.
4. The database migrations are run automatically when the server starts.
5. Start the server:
   ```bash
   npm start
   ```

**Frontend:**

1. Navigate to the `frontend` directory:
   ```bash
   cd frontend
   ```
2. Install dependencies:
   ```bash
   npm install
   ```
3. Start the development server:
   ```bash
   npm run dev
   ```

## Features

- **User Authentication:** Implements a secure and stateless authentication system using JSON Web Tokens (JWT). User passwords are encrypted using `bcrypt`. Users can register for a new account, log in, and log out.

- **Role-Based Access Control (RBAC):** The application supports two user roles:
    - `USER`: Can search for and book flights, hotels, and packages, and manage their own profile and bookings.
    - `ADMIN`: Has full access to the admin dashboard to manage all aspects of the application, including flights, hotels, packages, users, and bookings.

- **Flight Booking:**
    - **Search:** Users can search for flights based on source, destination, and departure date.
    - **Filter:** Search results can be filtered by the number of stops, airlines, and price range.
    - **Booking:** A simple and intuitive booking process.

- **Hotel Booking:**
    - **Search:** Users can search for hotels by city and check-in/check-out dates.
    - **Room Selection:** View available rooms in a hotel and select the desired room type.
    - **Booking:** A seamless booking experience for rooms.

- **Holiday Packages:** Users can browse through a variety of pre-curated holiday packages and book them directly.

- **Admin Dashboard:** A powerful dashboard for administrators that provides:
    - **Content Management:** Full CRUD (Create, Read, Update, Delete) functionality for flights, hotels, rooms, and holiday packages.
    - **User Management:** View, create, update, and delete users.
    - **Booking Management:** View and manage all user bookings.
    - **Statistics:** View key statistics about the platform.

- **User Profiles:** Authenticated users have a personal profile page where they can:
    - View their booking history.
    - Manage their personal information.

## Scripts

- **`npm run convert-airports`**: This script, located in the `Backend` directory, is used to convert airport data.

## Folder Structure

The project is organized into a monorepo with two main packages: `frontend` and `Backend`.

### `Backend`

The backend is a standard Express.js application with a service-oriented architecture.

```
src
├── controller  # Request handlers
├── database    # Database connection, schemas, and migration logic
├── middleware  # Express middleware
├── router      # API routes
├── service     # Business logic
├── utils       # Utility functions
└── validation  # Zod schemas for request validation
```

### `frontend`

The frontend is a React application built with Vite and uses a feature-based folder structure.

```
src
├── api         # Functions for making API requests
├── components  # Reusable UI components
├── context     # React context for state management
├── hooks       # Custom React hooks
├── lib         # Utility functions
├── pages       # Application pages
├── provider    # App-level providers
├── router      # Routing configuration
└── types       # TypeScript type definitions
```

## API Endpoints

The backend provides a RESTful API with role-based access.

- **`/api/public`**: Endpoints for public data (e.g., `GET /api/public/flights`, `GET /api/public/hotels`).
- **`/api/user`**: Endpoints for authenticated users (e.g., `POST /api/user/bookings`, `GET /api/user/profile`).
- **`/api/admin`**: Endpoints for administrative tasks (e.g., `POST /api/admin/flights`, `DELETE /api/admin/users/:id`).