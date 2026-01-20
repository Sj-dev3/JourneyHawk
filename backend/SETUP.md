# Quick Start Guide

## Step 1: Install Dependencies

Open terminal in the backend folder:

```bash
cd C:\Users\asisd\OneDrive\Documents\Projects\JourneyHawk\backend
npm install
```

## Step 2: Install MongoDB

### Option A: Local MongoDB (Recommended for Development)

1. Download MongoDB Community Server:
   https://www.mongodb.com/try/download/community

2. Install with default settings

3. MongoDB should start automatically

### Option B: MongoDB Atlas (Cloud - Free)

1. Go to https://www.mongodb.com/cloud/atlas/register
2. Create free account
3. Create a free cluster
4. Get connection string
5. Update `.env` file with your connection string:
   ```
   MONGODB_URI=mongodb+srv://username:password@cluster.mongodb.net/journeyhawk
   ```

## Step 3: Update .env File

Make sure `.env` has these values:

```
PORT=3000
NODE_ENV=development
MONGODB_URI=mongodb://localhost:27017/journeyhawk
JWT_SECRET=journeyhawk-secret-key-2025
JWT_EXPIRE=7d
CORS_ORIGIN=*
```

## Step 4: Start the Server

```bash
npm run dev
```

You should see:
```
✅ MongoDB Connected: localhost
🚀 JourneyHawk API Server
Server running on port 3000
```

## Step 5: Test the API

Open browser or use curl:

```bash
# Test if server is running
curl http://localhost:3000/api/health

# Or visit in browser:
http://localhost:3000/api/health
```

You should see:
```json
{
  "success": true,
  "message": "API Health Check OK",
  "timestamp": "2025-01-18T..."
}
```

## Step 6: Test User Signup

Use Postman, Thunder Client, or curl:

```bash
curl -X POST http://localhost:3000/api/auth/signup \
  -H "Content-Type: application/json" \
  -d "{\"username\":\"testuser\",\"email\":\"test@example.com\",\"password\":\"password123\",\"phone\":\"1234567890\",\"role\":\"host\"}"
```

You should get back a user object with a JWT token.

## Common Issues

### MongoDB not connecting?
- Make sure MongoDB service is running
- Check if `MONGODB_URI` in `.env` is correct
- For Windows: Services → MongoDB Server → Start

### Port 3000 already in use?
- Change `PORT=3001` in `.env`
- Or stop other service using port 3000

### npm install fails?
```bash
npm cache clean --force
npm install --legacy-peer-deps
```

## Next Steps

1. ✅ Backend is running
2. Connect your React Native app to this API
3. Test authentication flow
4. Implement GPS tracking
5. Add Socket.io for real-time features
