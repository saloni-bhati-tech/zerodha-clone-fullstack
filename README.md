# Stock Trading and Portfolio Dashboard

A full-stack stock trading dashboard inspired by modern online trading platforms. This project demonstrates frontend development, backend API integration, and database connectivity.

## Features

- Interactive stock watchlist
- Buy order interface
- Backend API for submitting buy orders
- Order history retrieved from MongoDB
- Holdings and positions data retrieval
- MongoDB Atlas integration
- React-based dashboard

## Technology Stack

- **Frontend:** React.js, JavaScript, HTML, CSS
- **Backend:** Node.js, Express.js
- **Database:** MongoDB Atlas, Mongoose
- **API Integration:** REST APIs, Axios

## Project Structure

- `frontend/` – Frontend application files
- `dashboard/` – React trading dashboard
- `backend/` – Express server, API routes, and database models

## How to Run Locally

### 1. Clone the repository

```bash
git clone https://github.com/saloni-bhati-tech/zerodha-clone-fullstack.git
cd zerodha-clone-fullstack
```

### 2. Start the backend

```bash
cd backend
npm install
```

Create a `.env` file inside the backend directory:

```env
MONGO_URL=your_mongodb_connection_string
```

Start the backend:

```bash
node index.js
```

### 3. Start the dashboard

Open another terminal:

```bash
cd dashboard
npm install
npm start
```

Open `http://localhost:3000` in your browser.

## Learning Outcomes

- Frontend and backend integration
- REST API development and consumption
- MongoDB Atlas connectivity
- Order submission and data persistence
- Dynamic data retrieval in React

## Note

This is an educational stock trading dashboard. It demonstrates order submission and data management; it does not execute real stock market trades.