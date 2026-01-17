# HRMS Lite - Human Resource Management System

A modern full-stack HRMS application built with React, TypeScript, Express, and MongoDB. This system helps you manage employees and track attendance with a clean, intuitive interface.

## Project Overview

HRMS Lite is a lightweight Human Resource Management System designed for small to medium-sized organizations. It provides essential HR functionality including employee management and daily attendance tracking.

**Key Features:**
- Employee Management: Create, view, and delete employee records with auto-generated IDs
- Attendance Tracking: Mark daily attendance (Present/Absent) and view history
- Dashboard Analytics: Real-time attendance statistics and employee insights
- Responsive Design: Works seamlessly on desktop, tablet, and mobile devices
- Modern UI: Clean, professional interface with purple theme

## Tech Stack

**Frontend:**
- React 18 - UI library
- TypeScript - Type safety
- Vite - Build tool and dev server
- Tailwind CSS - Styling
- Axios - HTTP client for API requests
- React Router - Navigation
- React Hot Toast - Notifications
- React Hooks (useState, useEffect) - State management

**Backend:**
- Node.js - Runtime environment
- Express.js - Web framework
- MongoDB - Database
- Mongoose - Database ODM
- Zod - Validation
- CORS - Cross-origin support
- dotenv - Environment variables

## Steps to Run Locally

### Prerequisites

Make sure you have these installed:
- Node.js (v18 or higher)
- MongoDB (local installation or MongoDB Atlas account)
- Git
- npm (comes with Node.js)

### Step 1: Clone the Repository

```bash
git clone <repository-url>
cd HRMS
```

### Step 2: Install Backend Dependencies

```bash
cd backend
npm install
```

### Step 3: Set Up Backend Environment

Create a `.env` file in the `backend/` directory:

```env
MONGODB_URI=mongodb://localhost:27017/hrms_lite
PORT=8000
CORS_ORIGINS=http://localhost:5173,http://localhost:3000
```

**Notes:**
- For local MongoDB: Use `mongodb://localhost:27017/hrms_lite`
- For MongoDB Atlas: Use your connection string from Atlas
- Change PORT if 8000 is already in use

### Step 4: Install Frontend Dependencies

Open a new terminal:

```bash
cd frontend
npm install
```

### Step 5: Set Up Frontend Environment

Create a `.env` file in the `frontend/` directory:

```env
VITE_API_URL=http://localhost:8000
```

**Note:** For production, replace with your live backend URL like `https://api.yourdomain.com`

### Step 6: Start MongoDB

**If using local MongoDB:**
- macOS/Linux: Run `mongod` in terminal
- Windows: Start MongoDB service or run `net start MongoDB`

**If using MongoDB Atlas:**
- No local setup needed, just use your Atlas connection string in backend `.env`

### Step 7: Start Backend Server

In the backend directory:

```bash
cd backend
npm run dev
```

You should see the server running on http://localhost:8000

### Step 8: Start Frontend Server

Open a new terminal in the frontend directory:

```bash
cd frontend
npm run dev
```

The frontend will start on http://localhost:5173

### Step 9: Access the Application

Open your browser and go to:
- Frontend: http://localhost:5173
- Backend API: http://localhost:8000

## Available Scripts

**Backend:**
```bash
npm run dev    # Start development server
npm start      # Start production server
```

**Frontend:**
```bash
npm run dev    # Start development server
npm run build  # Build for production
npm run preview # Preview production build
npm run lint   # Run code quality checks
```

## Assumptions and Limitations

### Assumptions

1. **MongoDB Setup**: MongoDB is either installed locally or accessible via MongoDB Atlas. Database is created automatically on first connection.

2. **Ports**: Backend uses port 8000, frontend uses port 5173. These should be available on your system.

3. **Employee IDs**: Auto-generated in format EMP001, EMP002, etc. Cannot be customized.

4. **Dates**: Attendance dates stored in ISO format (YYYY-MM-DD). No future dates allowed. Uses server local timezone.

5. **API Communication**: Frontend connects to backend URL specified in VITE_API_URL environment variable.

### Limitations

1. **No Authentication**: No user login or role-based access control. Anyone with the URL can access all features.

2. **No Employee Updates**: Employees can only be created or deleted. No edit functionality.

3. **Hard Delete Only**: Employee deletion is permanent. No recovery mechanism.

4. **Basic Search**: Limited search by name, email, or department. Pagination fixed at 10 items per page.

5. **No Bulk Operations**: Attendance must be marked individually. No bulk employee import/export.

6. **Limited Error Handling**: Basic error messages only. No comprehensive logging system.

7. **No Testing**: No unit or integration tests included.

8. **No Docker**: Manual setup required. No Docker configuration provided.

9. **Single Date Filter**: Attendance filtering limited to single date. No date range filtering.

10. **No Export/Import**: Cannot export or import employee or attendance data.

## Project Structure

```
HRMS/
├── backend/           # Node.js/Express Backend
│   ├── controllers/   # Request handlers
│   ├── models/        # Database models
│   ├── routes/        # API routes
│   ├── validators/    # Validation schemas
│   └── server.js      # Entry point
│
├── frontend/          # React/TypeScript Frontend
│   ├── src/
│   │   ├── components/  # React components
│   │   ├── pages/       # Page components
│   │   ├── hooks/       # Custom hooks
│   │   ├── lib/         # Utilities & API client
│   │   └── types/       # TypeScript types
│   └── public/          # Static assets
│
└── docs/              # Documentation
```

## Environment Variables

**Backend (`backend/.env`):**
```env
MONGODB_URI=mongodb://localhost:27017/hrms_lite
PORT=8000
CORS_ORIGINS=http://localhost:5173,http://localhost:3000
```

**Frontend (`frontend/.env`):**
```env
VITE_API_URL=http://localhost:8000
```

**Important:** Never commit `.env` files to version control. They contain sensitive configuration.

## Documentation

For more details, see:
- `docs/PROJECT_STRUCTURE.md` - Code organization guidelines
- `docs/ATTENDANCE_FEATURES.md` - Attendance feature documentation
- `docs/CONTRIBUTING.md` - Contribution guidelines

## Contributing

Contributions are welcome! Please read the contributing guide before submitting pull requests.

## License

This project is licensed under the MIT License.

## Support

For issues or questions, please open an issue on GitHub.