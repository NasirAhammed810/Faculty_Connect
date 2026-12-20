# FacultyConnect – Faculty & Student Management System

A MERN-stack web application designed to simplify academic communication and management between administrators, faculty members, and students through a centralized platform.

## 📌 Project Overview

FacultyConnect is a full-stack web application developed to streamline academic activities within an educational institution. It provides separate functionalities for administrators, faculty members, and students through role-based access.

The application brings important academic operations such as assignment management, attendance tracking, timetable management, grading, announcements, and communication into one platform.

## 🎯 Problem Statement

Educational institutions often manage academic activities through multiple disconnected systems, making communication, assignment tracking, attendance management, and academic monitoring difficult.

FacultyConnect aims to address this problem by providing a centralized platform where administrators, faculty members, and students can access their respective academic functionalities.

## ✨ Key Features

### 1. Role-Based Authentication
- Separate access for Admin, Faculty, and Student.
- JWT-based authentication.
- Email OTP verification.
- Protected routes and role-based authorization.

### 2. Admin Dashboard
- Manage faculty and student information.
- Monitor academic activities.
- Manage institutional information.

### 3. Faculty Dashboard
- Create and manage assignments.
- View student submissions.
- Evaluate submissions and assign grades.
- Manage student attendance.
- Access timetable information.

### 4. Student Dashboard
- View available assignments.
- Submit assignments.
- Check grades and feedback.
- View attendance information.
- Access timetable and announcements.

### 5. Communication and Notifications
- Academic announcements.
- Real-time communication using Socket.IO.
- Email OTP functionality.

## 🛠️ Technologies Used

| Category | Technologies |
|---|---|
| Frontend | React.js, HTML, CSS, JavaScript |
| Backend | Node.js, Express.js |
| Database | MongoDB |
| Authentication | JSON Web Token (JWT) |
| Email Service | Nodemailer |
| OTP Management | Redis |
| Real-Time Communication | Socket.IO |
| API Testing | Postman |
| Version Control | Git, GitHub |

## 🏗️ Application Architecture

FacultyConnect follows a client-server architecture.

```text
             FacultyConnect
                    |
          React.js Frontend
                    |
             API Requests
                    |
          Node.js + Express
                    |
        -----------------------
        |          |          |
   Controllers   Routes   Middleware
        |          |          |
        -----------------------
                    |
              MongoDB
                    |
           Application Data
```

### Architecture Description

- **Frontend:** React.js provides the user interface and handles user interactions.
- **Backend:** Node.js and Express.js manage business logic and API requests.
- **Database:** MongoDB stores user information and academic records.
- **Authentication:** JWT manages authenticated sessions and access control.
- **Communication:** Socket.IO supports real-time communication.
- **Email Verification:** Nodemailer and Redis support OTP-based email verification.

## 📂 Project Structure

The following is a conceptual structure. Update it to match the actual repository folders.

```text
Faculty_Connect/
│
├── Edu Pulse/
│   ├── frontend/
│   └── backend/
│
├── Reactnative/
│
├── screenshots/
│
├── .gitignore
└── README.md
```

## ⚙️ Installation and Setup

### Prerequisites

Make sure you have installed:

- Node.js
- npm
- MongoDB or MongoDB Atlas
- Git
- Visual Studio Code

### Step 1: Clone the Repository

```bash
git clone https://github.com/NasirAhammed810/Faculty_Connect.git

cd Faculty_Connect
```

### Step 2: Install Dependencies

Navigate to the frontend and backend directories and install their dependencies.

```bash
npm install
```

Run this command separately inside each application's directory.

### Step 3: Configure Environment Variables

Create a `.env` file in the backend directory.

Example configuration:

```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
EMAIL_USER=your_email
EMAIL_PASS=your_email_app_password
REDIS_URL=your_redis_connection_url
```

Use the environment variable names expected by your actual source code. Never commit real credentials to GitHub.

### Step 4: Run the Application

Start the backend:

```bash
npm run dev
```

Start the frontend in a separate terminal:

```bash
npm start
```

The commands may differ depending on the scripts configured in your `package.json`.

## 🧪 Testing

The following major workflows should be verified:

| Test Scenario | Expected Result |
|---|---|
| User login | Authenticated successfully |
| Invalid login credentials | Appropriate error message |
| Role-based access | Unauthorized access restricted |
| Assignment creation | Assignment stored successfully |
| Assignment submission | Submission recorded |
| Grading | Updated grade displayed |
| Attendance | Attendance information retrieved |
| Invalid form submission | Validation message displayed |

Backend APIs can be tested using Postman.

## 🤖 AI-Assisted Development – Code0

Code0, a VS Code AI development extension, was used during the development and improvement of this application.

The following activities document the intended areas of AI assistance:

1. **Project Understanding:** Used Code0 to understand the existing project architecture, component relationships, and backend implementation.

2. **API Development and Review:** Used Code0 to review Express.js API endpoints, understand request-response handling, and identify potential improvements.

3. **Database Integration:** Used Code0 to understand MongoDB schemas, database operations, and validation requirements.

4. **Debugging and Refactoring:** Used Code0 to investigate application errors, review suggested solutions, and improve code readability and maintainability.

5. **Testing Assistance:** Used Code0 to identify important test scenarios and review application workflows.

### Independent Verification

AI-generated suggestions were reviewed before implementation. Code changes were independently checked, and application functionality was verified through relevant frontend workflows and backend API testing.

*Note: Update this section with the actual Code0 activities performed during the assessment.*

## 📸 Application Screenshots

Screenshots demonstrating the major application workflows will be added below.

| Module | Screenshot |
|---|---|
| Login Page | Add screenshot |
| Admin Dashboard | Add screenshot |
| Faculty Dashboard | Add screenshot |
| Student Dashboard | Add screenshot |
| Assignment Management | Add screenshot |
| Attendance Management | Add screenshot |

## 🚀 Future Enhancements

- Enhanced notification management.
- Advanced academic analytics and reporting.
- Improved mobile responsiveness.
- Additional automated testing.
- Improved deployment and monitoring.

## 👨‍💻 Developer

**Shaik Nasir Ahammed**

- GitHub: [NasirAhammed810](https://github.com/NasirAhammed810)
- Project Repository: [FacultyConnect](https://github.com/NasirAhammed810/Faculty_Connect)

## 📄 License

This project is developed for educational and academic purposes.

---

**FacultyConnect – Connecting Faculty, Students, and Academic Activities in One Platform.**
