# Highway Delight - Experience Booking Platform

A fullstack web application for booking adventure and travel experiences across India.

## Tech Stack

### Frontend
- **React 19** with TypeScript
- **Vite** for fast development and building
- **TailwindCSS 4** for styling
- **Axios** for API communication

### Backend
- **Node.js** with Express
- **MongoDB** with Mongoose ODM
- RESTful API architecture
- Modular controller-based routing

### Database
- **MongoDB** storing 15+ curated Indian experiences
- Collections: Experiences, Bookings
- Features: Pagination, search, filtering

## Project Structure

```
highwayDelight/
├── frontend/          # React + TypeScript frontend
│   ├── src/
│   │   ├── components/  # Reusable UI components
│   │   ├── pages/       # Page components (Home, Details, Checkout, Result)
│   │   └── lib/         # API client and utilities
│   └── public/
│
└── backend/           # Node.js + Express backend
    ├── controllers/   # Request handlers
    ├── models/        # MongoDB schemas
    ├── routes/        # API endpoints
    └── test&seed/     # Database seeding scripts
```

## Features

- 🏔️ Browse curated adventure experiences
- 🔍 Search and filter experiences
- 📄 Paginated results (9 items per page)
- 📝 Detailed experience information
- 💳 Booking flow with checkout
- 🎫 Booking confirmation

## Getting Started

### Prerequisites
- Node.js (v18 or higher)
- MongoDB installed and running

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/govindmehta/HighwayDeliteAssignment.git
   cd highwayDelight
   ```

2. **Setup Backend**
   ```bash
   cd backend
   npm install
   npm run seed    # Seed database with experiences
   npm start       # Start backend server (port 5000)
   ```

3. **Setup Frontend**
   ```bash
   cd frontend
   npm install
   npm run dev     # Start frontend server (port 5173)
   ```

4. **Access the application**
   - Frontend: https://highway-delite-assignment-khaki.vercel.app
   - Backend API: https://highwaydeliteassignment-lbei.onrender.com

## API Endpoints

- `GET /api/experiences` - Get all experiences (with pagination & search)
- `GET /api/experiences/:id` - Get single experience details
- `POST /api/bookings` - Create a new booking
- `GET /api/bookings/:id` - Get booking details

## License

MIT
