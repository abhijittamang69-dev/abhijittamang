# 🚀 Synaptix Backend - Render Deployment Guide

## 📦 What's Included

| File | Purpose |
|------|---------|
| `server.js` | Express server with MongoDB, JWT auth, Bookings & Inquiries APIs |
| `package.json` | Dependencies |
| `.env.example` | Environment variables template |

## 🚀 Deploy to Render (Step by Step)

### Step 1: Create MongoDB Atlas Database

1. Go to [mongodb.com](https://mongodb.com) and create a free account
2. Create a new cluster (free tier is fine)
3. Click "Connect" → "Drivers" → "Node.js"
4. Copy the connection string (looks like):
   ```
   mongodb+srv://username:password@cluster0.xxxxx.mongodb.net/synaptix?retryWrites=true&w=majority
   ```
5. Replace `username` and `password` with your database user credentials

### Step 2: Create Render Web Service

1. Go to [render.com](https://render.com) and sign up
2. Click "New" → "Web Service"
3. Connect your GitHub repo OR use "Create from Blueprint"
4. **If creating manually:**
   - **Name:** `synaptix-api` (or any name)
   - **Runtime:** Node
   - **Build Command:** `npm install`
   - **Start Command:** `npm start`
   - **Plan:** Free

### Step 3: Add Environment Variables

In Render Dashboard → Your Service → Environment:

| Key | Value |
|-----|-------|
| `MONGODB_URI` | `mongodb+srv://...` (your Atlas URI) |
| `JWT_SECRET` | `any-random-secret-string-12345` |
| `ADMIN_PASSWORD` | `synaptix2026` |
| `FRONTEND_URL` | `https://your-netlify-url.netlify.app` |
| `NODE_ENV` | `production` |

### Step 4: Deploy

Click "Deploy" and wait for the build to complete.

Your API will be at: `https://synaptix-api.onrender.com`

## 🔗 API Endpoints

| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| POST | `/api/auth/admin-login` | No | Admin login |
| POST | `/api/bookings` | No | Create booking |
| GET | `/api/bookings` | Yes | List all bookings |
| PATCH | `/api/bookings/:id` | Yes | Update booking status |
| POST | `/api/inquiries` | No | Create inquiry |
| GET | `/api/inquiries` | Yes | List all inquiries |
| GET | `/api/inquiries/:id` | Yes | Get single inquiry |
| PATCH | `/api/inquiries/:id` | Yes | Update inquiry status |
| DELETE | `/api/inquiries/:id` | Yes | Delete inquiry |
| GET | `/api/dashboard` | Yes | Dashboard stats |
| GET | `/api/health` | No | Health check |

## 🔐 Admin Login

- **Password:** `synaptix2026` (set in environment variables)
- The frontend admin panel uses this password

## 🛠️ Local Development

```bash
# 1. Install dependencies
npm install

# 2. Create .env file (copy from .env.example)
cp .env.example .env

# 3. Edit .env with your values
# MONGODB_URI=mongodb://localhost:27017/synaptix
# JWT_SECRET=dev-secret
# ADMIN_PASSWORD=synaptix2026

# 4. Run server
npm run dev
```

Server runs at `http://localhost:3000`

## 📞 Support

**Abhijit Tamang**
Synaptix Solutions Ltd, Nepal
📞 +977-9865057546
📧 abhijittamang69@gmail.com
