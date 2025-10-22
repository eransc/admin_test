# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Tech Stack

- **Backend**: Node.js + Express
- **Database**: MongoDB with Mongoose ODM
- **Frontend**: Vanilla JavaScript (no framework)
- **Authentication**: JWT tokens via express-jwt

## Development Setup

### Required Environment Variables

Create a `.env` file in the root directory with:
- `db` - MongoDB connection URI
- `secret` - JWT secret for token signing
- `PORT` - (optional) Server port, defaults to 3000

### Running the Application

```bash
npm install          # Install dependencies
npm start            # Start server with nodemon (watches for changes)
```

The server runs on port 3000 by default and serves static files from `public/`.

## Architecture Overview

### Backend Structure

The backend follows a modular Express pattern:

- **`server/app.js`** - Main application entry point. Initializes Express, sets up body-parser, serves static files from `public/`, mounts API router at `/api`, and connects to MongoDB.

- **`server/common/`** - Shared utilities:
  - `db.js` - MongoDB connection using Mongoose
  - `security.js` - JWT token validation and decoding utilities
  - `authService.js` - In-memory service tracking currently logged-in users

- **`server/users/`** - User domain:
  - `routes.js` - Defines API endpoints and maps them to controller functions
  - `users.js` - Controller functions for user operations (register, authenticate, getUserInfo, getOnlineUsers, logout)

- **`server/models/`** - Mongoose schemas and models:
  - `User.js` - User model with fields: username, email, first_name, last_name, password

### Frontend Structure

The frontend is a single-page application using vanilla JavaScript:

- **`public/index.html`** - Main HTML file containing the app shell with navigation and two main views (Auth form and Dashboard)

- **`public/lib/`** - Client-side modules:
  - `auth.js` - Auth class handling registration and login via XMLHttpRequest
  - `router.js` - Simple hash-based routing that shows/hides views based on URL hash
  - `dashboard.js` - Dashboard class that fetches and displays online users
  - `eventHub.js` - Custom event handling (if present)
  - `utils.js` - Utility functions (if present)

- **`public/config.js`** - Client configuration containing the API base URL

### Key Architectural Patterns

1. **Route Registration**: Routes are defined in `routes.js` files that export a function accepting an Express router. The function registers all routes for that domain.

2. **Authentication Flow**:
   - User registers/logs in via frontend forms
   - Backend validates credentials and returns JWT token
   - Token stored in localStorage on client
   - Token sent in Authorization header for protected routes
   - AuthService tracks logged-in users in memory

3. **Client-Side Routing**: Hash-based routing (`#/authenticate`, `#/dashboard`, `#/logout`) with anchor click handlers that show/hide DOM elements.

4. **Custom Events**: Frontend uses CustomEvent API for inter-component communication (e.g., "notify" and "login" events).

## API Endpoints

All endpoints are prefixed with `/api/users`:

- `POST /register` - Create new user account
- `POST /authenticate` - Login and receive JWT token
- `GET /getuserinfo` - Get user info from token (requires Authorization header)
- `GET /getOnlineUsers` - Get list of currently logged-in users
- `GET /logout?username=<email>` - Remove user from online users list

## Known Issues and Limitations

1. **Security Concerns**:
   - Passwords are stored in plaintext in the database (no hashing)
   - No input validation or sanitization
   - JWT secret should be strong and kept secure

2. **Bug in authService.js**: The `removeUser()` method uses `array.pop()` which removes the last element, not the specified user. Should use `array.filter()` or `array.splice()` with `indexOf()`.

3. **Bug in public/lib/auth.js**: The `login()` method references undefined variables `first_name` and `last_name` in the params string on line 32.

4. **No Test Suite**: Currently no tests are configured. The package.json test script exits with an error.

5. **In-Memory State**: The AuthService stores online users in memory, which will be lost on server restart and doesn't scale across multiple server instances.

## Common Modifications

### Adding New API Endpoints

1. Create controller function in appropriate file under `server/<domain>/`
2. Register route in `server/<domain>/routes.js`
3. Update client-side code to call the new endpoint

### Adding New Mongoose Models

1. Create model file in `server/models/`
2. Define schema using `new Schema({})`
3. Export using `mongoose.model(ModelClass, schema, collectionName)`

### Working with JWT Tokens

- Tokens are signed using `jwt.sign(payload, process.env.secret, options)` in `server/users/users.js`
- Token decoding/validation is in `server/common/security.js`
- Tokens expire after 5 minutes (configured in authenticate function)
