# TrimlyQ - Salon Booking App

TrimlyQ is a full-stack salon booking application where users can view salons, check salon services, and book appointments.

## Project Structure

```bash
trimlyQ/
├── frontend/
└── backend/
```

## How to Run

### 1. Clone Repository

```bash
git clone https://github.com/amanshakyano-ux/trimlyQ.git
cd trimlyQ
```

### 2. Backend Setup

```bash
cd backend
npm install
```

Create a `.env` file inside the `backend` folder and add your environment variables.

```env
PORT=3000
DB_NAME=your_database_name
DB_USER=your_database_user
DB_PASSWORD=your_database_password
DB_HOST=localhost
JWT_SECRET=your_jwt_secret
```

Run backend:

```bash
npm start
```

### 3. Frontend Setup

Open a new terminal from the project root:

```bash
cd frontend
npm install
npm run dev
```

## Usage

- Users can view salons and services without login.
- Users need to login/signup to book an appointment.
- Salon owners can manage salons, services, and bookings.

## Tech Stack

- React.js
- Node.js
- Express.js
- MySQL
- Sequelize
- JWT Authentication