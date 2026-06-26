# Warehouse Optimization System

A full-stack warehouse management system with real-time updates, 
JWT authentication, and A* picking route optimization.

## Tech Stack
- **Backend:** Python, FastAPI, MongoDB (Motor), JWT, WebSockets
- **Frontend:** React, shadcn/ui, Recharts, Framer Motion

## Features
- Role-based auth (Admin / Manager / Staff)
- Inventory management with pagination
- A* algorithm for optimal picking routes
- Interactive warehouse grid layout
- Real-time updates via WebSockets
- Audit trail for all actions
- Analytics dashboard

## How to Run

### Backend
```bash
cd backend
python -m venv venv
source venv/bin/activate        # Mac/Linux
venv\Scripts\activate           # Windows
pip install -r requirements.txt
cp .env.example .env            # fill in your values
python -m uvicorn backend.server:app --reload --app-dir ..
```

### Frontend
```bash
cd frontend
npm install
cp .env.example .env
npm start
```

## Environment Variables
See `backend/.env.example` and `frontend/.env.example`