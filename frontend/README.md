# Highway Delight - Booking Platform

A full-stack booking platform for travel experiences built with React, TypeScript, Express, and MongoDB.

## Features

- **Browse Experiences**: View a curated list of adventure experiences with search and pagination
- **Detailed View**: See available dates, time slots, and spot availability
- **Smart Booking**: Prevents duplicate bookings for the same experience, date, and time
- **Promo Codes**: Apply discount codes (SAVE10, FLAT100, WELCOME, ADVENTURE20)
- **Real-time Availability**: Track available spots for each time slot
- **Responsive Design**: Yellow and black themed UI that works on all devices

## Tech Stack

### Frontend
- React 19 + TypeScript
- Vite
- TailwindCSS 4
- Shadcn UI Components
- React Router DOM
- Axios

### Backend
- Node.js + Express
- MongoDB + Mongoose
- CORS enabled
- Environment variables support

## Prerequisites

- Node.js (v18 or higher)
- MongoDB (local or cloud instance)
- npm or yarn

## Installation & Setup

### 1. Clone the repository
```bash
git clone <your-repo-url>
cd highwayDelight
```

### 2. Install Frontend Dependencies
```bash
npm install
```

### 3. Install Backend Dependencies
```bash
cd backend
npm install
cd ..
```

### 4. Configure Environment Variables

**Frontend** - Create `.env` in root directory:
```env
VITE_API_URL=http://localhost:5000/api
```

**Backend** - Create `backend/.env`:
```env
PORT=5000
MONGODB_URI=mongodb://localhost:27017/highway-delight
```

For MongoDB Atlas (cloud), use:
```env
MONGODB_URI=mongodb+srv://<username>:<password>@cluster.mongodb.net/highway-delight?retryWrites=true&w=majority
```

### 5. Start MongoDB

If using local MongoDB:
```bash
mongod
```

### 6. Seed the Database

```bash
cd backend
npm run dev
```

Then in another terminal, seed the database:
```bash
curl -X POST http://localhost:5000/api/seed
```

Or use Postman/browser to visit: `http://localhost:5000/api/seed` (POST request)

### 7. Start the Application

**Terminal 1 - Backend:**
```bash
cd backend
npm run dev
```

**Terminal 2 - Frontend:**
```bash
npm run dev
```

The app will be available at:
- Frontend: http://localhost:5173
- Backend: http://localhost:5000

## API Endpoints

### Experiences
- `GET /api/experiences` - Get all experiences (with pagination & search)
  - Query params: `page`, `limit`, `search`
- `GET /api/experiences/:id` - Get single experience

### Bookings
- `POST /api/bookings` - Create a new booking
- `GET /api/bookings/:email` - Get bookings by email

### Promo Codes
- `POST /api/promo/validate` - Validate promo code

### Utility
- `POST /api/seed` - Seed database with sample data
- `GET /api/health` - Health check

## Available Promo Codes

- **SAVE10** - 10% discount
- **FLAT100** - ₹100 flat discount
- **WELCOME** - 15% discount
- **ADVENTURE20** - 20% discount

## Validations

The system includes:
- Email format validation
- Duplicate booking prevention (same user, experience, date, time)
- Slot availability checking
- Promo code validation
- Form input validation

## Project Structure

```
highwayDelight/
├── backend/
│   ├── models/
│   │   ├── Experience.js
│   │   └── Booking.js
│   ├── server.js
│   ├── package.json
│   └── .env
├── src/
│   ├── components/
│   │   ├── ui/
│   │   │   ├── button.tsx
│   │   │   ├── card.tsx
│   │   │   ├── input.tsx
│   │   │   ├── label.tsx
│   │   │   └── badge.tsx
│   │   └── Navbar.tsx
│   ├── lib/
│   │   ├── api.ts
│   │   └── utils.ts
│   ├── pages/
│   │   ├── Home.tsx
│   │   ├── Details.tsx
│   │   ├── Checkout.tsx
│   │   └── Result.tsx
│   ├── App.tsx
│   └── main.tsx
├── package.json
└── .env
```

## Deployment

### Backend (Render/Railway)
1. Push code to GitHub
2. Connect repository to Render/Railway
3. Set environment variables
4. Deploy

### Frontend (Vercel/Netlify)
1. Build the project: `npm run build`
2. Deploy the `dist` folder
3. Set environment variable `VITE_API_URL` to your backend URL

### Database (MongoDB Atlas)
1. Create a free cluster at mongodb.com
2. Get connection string
3. Update `MONGODB_URI` in backend environment

## Development Notes

- Images are placeholders with gradient backgrounds - replace with actual images
- Tax rate is set to 5%
- Default slot availability is 10 per time slot
- Booking reference format: HUF + 5 digits + 2 letters (e.g., HUF56850)

## License

MIT
