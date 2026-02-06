# Money Manager - Setup & Development Guide

## Project Structure Fixed ✅

Your project is now properly organized:

```
money-manager/
├── frontend/              # React frontend (runs on port 3000)
│   ├── src/
│   ├── public/
│   ├── build/            # Built files
│   ├── node_modules/
│   └── package.json
│
├── backend/              # Node.js server (runs on port 5000)
│   ├── models/
│   ├── routes/
│   ├── middleware/
│   ├── node_modules/
│   └── package.json
│
└── Root config files
```

## Installation & Setup

### Method 1: Install Separately (Recommended)

**Frontend Setup:**
```bash
cd frontend
npm install
```

**Backend Setup:**
```bash
cd backend
npm install
```

### Method 2: Install All at Once
```bash
npm run install-all
```

## Running the Application

### Start Frontend (React)
```bash
cd frontend
npm start
```
- Runs on: `http://localhost:3000`
- Watches for changes automatically

### Start Backend (Node.js)
```bash
cd backend
npm start
```
- Runs on: `http://localhost:5000`
- Connect MongoDB and API routes

### Run Both (Development Mode)
From the root directory:
```bash
npm run dev
```
*(Requires `concurrently` package in root package.json)*

## Build Production Files

### Build Frontend
```bash
cd frontend
npm run build
```
- Creates optimized build in `frontend/build/`

### Verification ✅
- ✅ Frontend files moved to `frontend/` folder
- ✅ Backend files remain in `backend/` folder
- ✅ Each has independent `node_modules` and `package.json`
- ✅ Root `node_modules` removed (clean structure)
- ✅ Build completed successfully

## Key Files

- **Frontend Entry:** `frontend/src/index.js`
- **Frontend HTML:** `frontend/public/index.html`
- **Backend Entry:** `backend/server.js`
- **Frontend Config:** `frontend/package.json`
- **Backend Config:** `backend/package.json`
- **Root Config:** `package.json` (for managing both)

## Troubleshooting

### If you get module errors:
1. Make sure you're in the correct folder (`frontend/` or `backend/`)
2. Delete `node_modules` and `package-lock.json`
3. Run `npm install` again
4. Run `npm start`

### If build fails:
```bash
cd frontend
rm -r node_modules package-lock.json
npm install
npm run build
```

### Port Already in Use:
- Frontend (port 3000): Kill the process or use `npm start -- --port 3001`
- Backend (port 5000): Change port in `backend/server.js`

---
**Happy coding!** 🚀
