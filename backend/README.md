# JourneyHawk Backend API

Backend API for the JourneyHawk mobile application - A GPS tracking and safety management system for field trips and group events.

## Tech Stack

- **Runtime**: Node.js
- **Framework**: Express.js
- **Database**: MongoDB
- **Authentication**: JWT (JSON Web Tokens)
- **Real-time**: Socket.io (planned)

## Prerequisites

Before running this project, make sure you have:

- Node.js (v20.12.2 or higher)
- MongoDB (local installation or MongoDB Atlas account)
- npm or yarn

## Installation

1. **Navigate to backend folder**
   ```bash
   cd backend
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Set up environment variables**
   - Copy `.env.example` to `.env` (already created)
   - Update the values in `.env`:
     ```
     PORT=3000
     NODE_ENV=development
     MONGODB_URI=mongodb://localhost:27017/journeyhawk
     JWT_SECRET=your-secret-key-here
     JWT_EXPIRE=7d
     CORS_ORIGIN=http://localhost:8081
     ```

4. **Start MongoDB**
   - **Local MongoDB**: Make sure MongoDB service is running
   - **MongoDB Atlas**: Update `MONGODB_URI` with your connection string

5. **Run the server**
   ```bash
   # Development mode (with auto-restart)
   npm run dev

   # Production mode
   npm start
   ```

## API Endpoints

### Authentication
- `POST /api/auth/signup` - Register new user
- `POST /api/auth/login` - Login user
- `GET /api/auth/me` - Get current user (Protected)

### Rooms
- `POST /api/rooms/create` - Create new room (Host only)
- `POST /api/rooms/join` - Join room with code
- `GET /api/rooms/:id` - Get room details
- `GET /api/rooms/user/me` - Get all user's rooms
- `PUT /api/rooms/:id/leave` - Leave a room
- `DELETE /api/rooms/:id` - Delete room (Host only)

### Location
- `POST /api/location/update` - Update user location
- `GET /api/location/room/:roomId` - Get all locations in room

### Notifications
- `GET /api/notifications` - Get all notifications
- `POST /api/notifications/send` - Send notification
- `PUT /api/notifications/:id/read` - Mark as read
- `DELETE /api/notifications/:id` - Delete notification

## Database Models

### User
- username (unique)
- email (unique)
- password (hashed)
- phone
- role (attendee/host)

### Room
- roomCode (unique, auto-generated)
- name
- host
- attendees[]
- location
- notes
- startDate
- endDate
- isActive

### Location
- user
- room
- latitude
- longitude
- accuracy
- timestamp

### Notification
- from
- to
- type
- title
- message
- read
- room

## Testing

You can test the API using:
- Postman
- Thunder Client (VS Code extension)
- cURL
- Your React Native app

## Project Structure

```
backend/
├── src/
│   ├── config/
│   │   └── database.js
│   ├── controllers/
│   │   ├── authController.js
│   │   ├── roomController.js
│   │   ├── locationController.js
│   │   └── notificationController.js
│   ├── middleware/
│   │   ├── auth.js
│   │   └── errorHandler.js
│   ├── models/
│   │   ├── User.js
│   │   ├── Room.js
│   │   ├── Location.js
│   │   └── Notification.js
│   ├── routes/
│   │   ├── authRoutes.js
│   │   ├── roomRoutes.js
│   │   ├── locationRoutes.js
│   │   └── notificationRoutes.js
│   ├── utils/
│   │   ├── generateToken.js
│   │   └── generateRoomCode.js
│   └── server.js
├── .env
├── .gitignore
├── package.json
└── README.md
```

## Security

- Passwords are hashed using bcrypt
- JWT tokens for authentication
- Protected routes with middleware
- Role-based access control (Host/Attendee)
- CORS configured for frontend app

## Next Steps

- [ ] Implement Socket.io for real-time location updates
- [ ] Add push notifications integration
- [ ] Implement rate limiting
- [ ] Add API documentation (Swagger)
- [ ] Add comprehensive error logging
- [ ] Deploy to production (Render/Railway/AWS)

## Support

For issues or questions, contact the development team.
