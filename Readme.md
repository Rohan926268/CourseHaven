# CourseHaven

CourseHaven is a full-stack web application for browsing, enrolling, and managing online courses. The project is divided into two main parts: a React frontend and a Node.js/Express backend.

## Features

- User authentication and authorization
- Browse and search for courses
- Enroll in courses
- Admin dashboard for course management
- Secure payment integration (Stripe)
- Responsive UI

## Tech Stack

- **Frontend:** React, JavaScript, HTML, CSS
- **Backend:** Node.js, Express.js, MongoDB
- **Authentication:** JWT
- **Payments:** Stripe

## Folder Structure

```
courseHaven/
│
├── backend/      # Node.js/Express backend
│   ├── node_modules/
│   ├── src/
│   ├── .env
│   └── ...
│
├── frontend/     # React frontend
│   ├── node_modules/
│   ├── src/
│   ├── .env
│   └── ...
│
├── .gitignore
└── Readme.md
```

## Getting Started

### Prerequisites

- Node.js & npm
- MongoDB

### Setup

1. **Clone the repository:**
   ```sh
   git clone https://github.com/yourusername/courseHaven.git
   cd courseHaven
   ```

2. **Backend Setup:**
   ```sh
   cd backend
   npm install
   # Create a .env file based on .env.example
   npm start
   ```

3. **Frontend Setup:**
   ```sh
   cd ../frontend
   npm install
   npm start
   ```

4. **Access the app:**
   - Frontend: [http://localhost:5173](http://localhost:5173)
   - Backend: [http://localhost:5000](http://localhost:5000)

## Environment Variables

Configure the following environment variables in `backend/.env` and `frontend/.env` as needed:

- `PORT`
- `FRONTEND_URL`
- `MONGO_URI`
- `cloud_name`, `api_key`, `api_secret`
- `JWT_USER_PASSWORD`, `JWT_ADMIN_PASSWORD`
- `STRIPE_SECRET_KEY`
- `NODE_ENV`

## License

This project is licensed under the MIT License.

---
```// filepath: c:\Users\rohan\OneDrive\Desktop\courseproject\courseHaven\Readme.md

# CourseHaven

CourseHaven is a full-stack web application for browsing, enrolling, and managing online courses. The project is divided into two main parts: a React frontend and a Node.js/Express backend.

## Features

- User authentication and authorization
- Browse and search for courses
- Enroll in courses
- Admin dashboard for course management
- Secure payment integration (Stripe)
- Responsive UI

## Tech Stack

- **Frontend:** React, JavaScript, HTML, CSS
- **Backend:** Node.js, Express.js, MongoDB
- **Authentication:** JWT
- **Payments:** Stripe

## Folder Structure

```
courseHaven/
│
├── backend/      # Node.js/Express backend
│   ├── node_modules/
│   ├── src/
│   ├── .env
│   └── ...
│
├── frontend/     # React frontend
│   ├── node_modules/
│   ├── src/
│   ├── .env
│   └── ...
│
├── .gitignore
└── Readme.md
```

## Getting Started

### Prerequisites

- Node.js & npm
- MongoDB

### Setup

1. **Clone the repository:**
   ```sh
   git clone https://github.com/yourusername/courseHaven.git
   cd courseHaven
   ```

2. **Backend Setup:**
   ```sh
   cd backend
   npm install
   # Create a .env file based on .env.example
   npm start
   ```

3. **Frontend Setup:**
   ```sh
   cd ../frontend
   npm install
   npm start
   ```

4. **Access the app:**
   - Frontend: [http://localhost:5173](http://localhost:5173)
   - Backend: [http://localhost:5000](http://localhost:5000)

## Environment Variables

Configure the following environment variables in `backend/.env` and `frontend/.env` as needed:

- `PORT`
- `FRONTEND_URL`
- `MONGO_URI`
- `cloud_name`, `api_key`, `api_secret`
- `JWT_USER_PASSWORD`, `JWT_ADMIN_PASSWORD`
- `STRIPE_SECRET_KEY`
- `NODE_ENV`

## License

This project is licensed under the MIT