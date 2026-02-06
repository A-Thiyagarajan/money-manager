# Money Manager - Project Structure

## Folder Organization

This project has been reorganized into separate frontend and backend directories:

```
money-manager/
├── frontend/              # React frontend application
│   ├── src/             # React components and source code
│   ├── public/          # Static assets
│   ├── build/           # Build output
│   ├── package.json     # Frontend dependencies
│   ├── tailwind.config.js
│   └── postcss.config.js
│
├── backend/             # Node.js backend server
│   ├── models/          # Database models
│   ├── routes/          # API routes
│   ├── middleware/      # Express middleware
│   ├── server.js        # Main server file
│   ├── db.js            # Database configuration
│   └── package.json     # Backend dependencies
│
├── node_modules/        # Global dependencies (optional)
├── .git/                # Git configuration
├── README.md            # This file
└── package.json         # Root package.json for managing both apps
```

## Setup Instructions

### Install All Dependencies
```bash
npm run install-all
```

### Run Frontend (React)
```bash
cd frontend
npm start
# App will run on http://localhost:3000
```

### Run Backend (Node.js)
```bash
cd backend
npm start
# Server will run on http://localhost:5000
```

### Run Both (Development Mode)
```bash
npm run dev
# Requires 'concurrently' package
```

## Technologies

### Frontend
- React
- Tailwind CSS
- PostCSS

### Backend
- Node.js
- Express
- MongoDB

## Notes
- Frontend and backend can be run independently
- Each has its own `package.json` and dependencies
- Update environment variables in `backend/.env` before running
