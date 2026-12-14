# StudentHub – Full Stack Student Management System

A modern, full-stack Student Management System built using React.js, Node.js, Express.js, and MySQL. StudentHub provides a centralized platform to manage student records, track academic performance, monitor attendance, and visualize student analytics through an interactive dashboard.

## Project Overview

StudentHub is designed to simplify student record management with an intuitive interface and a RESTful backend API. The application connects a React frontend with a Node.js and Express backend, using MySQL for persistent data storage.

## Technologies Used

### Frontend
- React.js
- Vite
- JavaScript
- HTML5
- CSS3
- Lucide React
- Recharts
- Firebase Authentication

### Backend
- Node.js
- Express.js
- REST API
- MySQL
- mysql2
- dotenv
- CORS

## Key Features

### 1. Student Management
- Add new student records.
- View and manage student details.
- Update existing student information.
- Delete student records.
- Search and manage student data.

### 2. Dashboard and Analytics
- Interactive dashboard with student statistics.
- Visual representation of student analytics.
- Charts for academic insights.
- Recent activity timeline.

### 3. Exam Marks Management
- Add examination marks.
- Edit and delete exam records.
- Search and filter examination details.
- Calculate percentage based on obtained and maximum marks.
- Generate downloadable student exam reports in PDF format.

### 4. Attendance Management
- Track student attendance.
- View attendance information.

### 5. User Interface
- Responsive dashboard layout.
- Interactive navigation sidebar.
- Light and dark themes.
- Animated interface elements.
- Student profile view.

### 6. Authentication
- Firebase Authentication integration.

## Project Structure

```text
CodoMax_Task4_FullStack_Student_Management/
│
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── assets/
│   │   ├── components/
│   │   ├── firebase/
│   │   ├── hooks/
│   │   ├── services/
│   │   ├── utils/
│   │   ├── App.jsx
│   │   ├── App.css
│   │   └── main.jsx
│   ├── package.json
│   └── vite.config.js
│
├── backend/
│   ├── config/
│   │   └── db.js
│   ├── routes/
│   │   ├── studentRoutes.js
│   │   └── examRoutes.js
│   ├── server.js
│   └── package.json
│
└── .gitignore
```

## REST API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/students` | Retrieve students |
| POST | `/api/students` | Add a student |
| PUT | `/api/students/:id` | Update a student |
| DELETE | `/api/students/:id` | Delete a student |
| GET | `/api/exam-marks` | Retrieve exam marks |
| POST | `/api/exam-marks` | Add exam marks |
| PUT | `/api/exam-marks/:id` | Update exam marks |
| DELETE | `/api/exam-marks/:id` | Delete exam marks |

## Installation and Setup

### Prerequisites

Install the following:
- Node.js and npm
- MySQL Server
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/S-doll07/CodoMax_Task4_FullStack_Student_Management.git
```

### 2. Configure the Database

Create a MySQL database named:

```sql
CREATE DATABASE student_management;
```

Create the required `students` and `exam_marks` tables using the schema from the backend project/database setup.

### 3. Configure Backend Environment Variables

Navigate to the backend folder:

```bash
cd backend
```

Create a `.env` file and configure your own database credentials:

```env
PORT=5000
DB_HOST=localhost
DB_USER=root
DB_PASSWORD=your_mysql_password
DB_NAME=student_management
```

Do not upload your `.env` file or database passwords to GitHub.

### 4. Install Backend Dependencies

```bash
npm install
```

### 5. Start the Backend Server

```bash
npm start
```

The backend server runs at:

```text
http://localhost:5000
```

### 6. Install Frontend Dependencies

Open another terminal:

```bash
cd frontend
npm install
```

### 7. Start the Frontend

```bash
npm run dev
```

Open the frontend in your browser:

```text
http://localhost:5173
```

## Learning Outcomes

Through this project, I gained practical experience in:

- Full-stack application development.
- React component-based architecture.
- Building RESTful APIs using Node.js and Express.
- MySQL database integration.
- Frontend and backend communication.
- CRUD operations.
- Data visualization and analytics.
- Git and GitHub version control.
- Managing a complete full-stack project structure.

## Developer

**Sarudharshini B**

B.E. Computer Science and Engineering

GitHub: [S-doll07](https://github.com/S-doll07)

---

*Developed as part of the CodoMax Full Stack Development – Week 4 project.*
