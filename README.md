# 🏥 CareLoop – Doctor Appointment Booking Application

**CareLoop** is a full-stack doctor appointment booking web application built using the MERN stack. It helps patients easily find doctors, search for doctors based on their health problems, book appointments, manage their bookings, and cancel appointments whenever needed.

The main goal of CareLoop is to make the doctor appointment booking process simple, fast, and convenient.

---

## 🌐 Live Demo

- **Live Website:** https://doct-mern.vercel.app
- **Backend API:** https://doct-mern.onrender.com/
- **GitHub Repository:** https://github.com/Student-Nikhil/doct-mern

---

## 📌 Table of Contents

1. About the Project
2. Key Features
3. Technology Stack
4. Project Architecture
5. Project Folder Structure
6. Database Design
7. API Endpoints
8. Authentication and Security
9. Installation and Setup
10. Environment Variables
11. Deployment
12. Future Improvements
13. Learning Outcomes
14. Author

---

## 📖 About the Project

CareLoop is designed to solve common problems faced by patients when booking doctor appointments.

Traditionally, patients need to call clinics, ask about available doctors, check their specialties, and confirm appointment timings.

CareLoop makes this process easier by providing an online platform where patients can:

- Create an account and securely log in.
- Explore available doctors.
- Search doctors by name, specialty, or illness.
- View doctor details and available time slots.
- Book doctor appointments.
- Upload medical reports during booking.
- View their appointment history.
- Cancel previously booked appointments.

The application uses a React frontend and a Node.js and Express backend connected to a MongoDB database.

---

## ✨ Key Features

### 👤 User Authentication
- User registration and login.
- Secure password hashing using bcrypt.
- JWT-based authentication.
- Protected API routes.
- Token-based user verification.

### 👨‍⚕️ Doctor Management
- Display available doctors.
- View doctor profiles and specialties.
- Search doctors by name.
- Filter doctors by specialty.
- Search doctors based on illnesses they treat.
- Display doctor experience, fees, ratings, and available slots.

### 📅 Appointment Management
- Book doctor appointments.
- Select appointment date and time.
- Add illness details and comments.
- Upload medical reports.
- Prevent booking for past dates.
- Check doctor availability.
- Prevent duplicate bookings for the same time slot.
- View personal appointment history.
- Cancel booked appointments.
- Keep cancelled appointments in the database for history.

### 🏥 Medical Services
- Display available medical services.
- Show service descriptions and related specialties.
- Allow visitors to explore services without logging in.

### 📁 File Upload
- Upload medical reports.
- Support image and PDF files.
- Maximum file size of 5 MB.
- Random file names to avoid overwriting existing files.

### 🔐 Security and Validation
- Backend-side input validation.
- Password protection using bcrypt.
- JWT authentication middleware.
- Protected user-specific routes.
- Safe doctor search.
- Environment variables for sensitive information.
- Centralized error handling.

### 📱 User Experience
- Responsive user interface.
- Easy navigation.
- Simple appointment booking process.
- Clear information about doctors and services.

---

## 🛠️ Technology Stack

### Frontend
- **React.js** – Building the user interface.
- **Redux Toolkit** – State management.
- **React Router** – Page navigation.
- **Tailwind CSS** – Styling and responsive design.

### Backend
- **Node.js** – JavaScript runtime environment.
- **Express.js** – Backend framework.
- **MongoDB** – NoSQL database.
- **Mongoose** – MongoDB object modeling.
- **JWT** – User authentication.
- **Bcrypt** – Password hashing.
- **Multer** – File uploads.

### Tools and Deployment
- **Git & GitHub** – Version control and source code management.
- **Postman** – API testing.
- **MongoDB Atlas** – Cloud database hosting.
- **Render** – Backend deployment.
- **Vercel** – Frontend deployment.
- **VS Code** – Code editor.

---

## 🏗️ Project Architecture

CareLoop follows a frontend-backend architecture.

```text
                 USER
                   |
                   v
            REACT FRONTEND
                   |
                   | API Requests
                   v
            EXPRESS SERVER
                   |
                   v
              MIDDLEWARE
                   |
                   v
              API ROUTES
                   |
                   v
             MONGOOSE MODELS
                   |
                   v
               MONGODB
                   |
                   v
            API RESPONSE
                   |
                   v
            REACT FRONTEND
```

### How It Works

1. The user interacts with the React frontend.
2. The frontend sends API requests to the Express backend.
3. Middleware checks authentication and other required conditions.
4. Routes handle the application logic.
5. Mongoose communicates with MongoDB.
6. The backend sends the response to the frontend.
7. The frontend displays the updated information.

---

## 📂 Project Folder Structure

```text
CareLoop/
│
├── client/
│   ├── public/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── redux/
│   │   ├── assets/
│   │   └── ...
│   │
│   └── package.json
│
├── server/
│   ├── config/
│   │   └── db.js
│   │
│   ├── middleware/
│   │   ├── auth.js
│   │   └── upload.js
│   │
│   ├── models/
│   │   ├── User.js
│   │   ├── Doctor.js
│   │   ├── Service.js
│   │   └── Appointment.js
│   │
│   ├── routes/
│   │   ├── auth.js
│   │   ├── doctors.js
│   │   ├── services.js
│   │   └── appointments.js
│   │
│   ├── server.js
│   ├── seed.js
│   └── package.json
│
└── README.md
```

*Note: The folder structure above represents the main project organization. Check your actual repository before making any changes to file names.*

---

## 🗄️ Database Design

CareLoop uses MongoDB with four main collections.

### 1. User Collection

Stores patient account information.

| Field | Description |
|---|---|
| name | User's full name |
| email | Unique email address |
| phone | Contact number |
| password | Hashed password |
| age | User's age |
| gender | User's gender |
| address | User's address |
| avatar | Profile image |

### 2. Doctor Collection

Stores doctor information.

| Field | Description |
|---|---|
| name | Doctor's name |
| specialty | Medical specialty |
| treats | Illnesses treated |
| experience | Years of experience |
| fee | Consultation fee |
| rating | Doctor rating |
| about | Doctor description |
| image | Doctor profile image |
| slots | Available appointment slots |

### 3. Service Collection

Stores medical services.

| Field | Description |
|---|---|
| title | Service name |
| description | Service description |
| icon | Service icon |
| specialty | Related specialty |

### 4. Appointment Collection

Stores appointment information.

| Field | Description |
|---|---|
| user | Reference to User |
| doctor | Reference to Doctor |
| date | Appointment date |
| time | Appointment time |
| illness | Patient's illness |
| comments | Additional comments |
| report | Medical report file path |
| status | Booked or Cancelled |

**Database Relationships:**

- One user can have multiple appointments.
- One doctor can have multiple appointments.
- Each appointment is connected to one user and one doctor through their IDs.
- Mongoose populate is used to retrieve related doctor information.

---

## 🔗 API Endpoints

The backend provides REST APIs for authentication, doctors, services, and appointments.

### Authentication APIs

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/auth/register` | Register a new user |
| POST | `/api/auth/login` | Login user |

### Doctor APIs

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/doctors` | Get doctor list |
| GET | `/api/doctors?specialty=Cardiologist` | Search by specialty |
| GET | `/api/doctors?search=migraine` | Search by illness or keyword |

### Service APIs

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/services` | Get available services |

### Appointment APIs

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/appointments` | Book an appointment |
| GET | `/api/appointments` | Get logged-in user's appointments |
| PATCH | `/api/appointments/:id/cancel` | Cancel an appointment |

**Note:** Protected endpoints require a valid JWT token in the Authorization header.

```http
Authorization: Bearer YOUR_JWT_TOKEN
```

---

## 🔒 Authentication and Security

Security is an important part of CareLoop.

The following security practices are used:

- **JWT Authentication:** Verifies logged-in users.
- **Bcrypt Hashing:** Protects user passwords.
- **Protected Routes:** Prevents unauthorized access.
- **Input Validation:** Checks user information on the backend.
- **File Validation:** Allows only supported file types and size limits.
- **Environment Variables:** Keeps sensitive information outside the source code.
- **CORS:** Controls which frontend origin can access the backend.
- **Error Handling:** Returns clear error responses without exposing sensitive details.

---

## ⚙️ Installation and Setup

Follow these steps to run CareLoop on your local machine.

### Prerequisites

Make sure you have installed:

- Node.js
- npm
- MongoDB or a MongoDB Atlas account
- Git

### Step 1: Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### Step 2: Open the Project

```bash
cd CareLoop
```

### Step 3: Setup the Backend

```bash
cd server
npm install
```

Create a `.env` file inside the server folder and add your required environment variables.

### Step 4: Start the Backend

```bash
npm start
```

### Step 5: Setup the Frontend

Open another terminal:

```bash
cd client
npm install
```

### Step 6: Start the Frontend

```bash
npm start
```

The frontend and backend should now be running locally, using the ports and configuration defined in your project.

---

## 🔑 Environment Variables

Create a `.env` file in the server folder.

Example:

```env
PORT=8080
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_secret_key
CLIENT_URL=http://localhost:3000
```

Configure the frontend API URL according to your frontend configuration.

**Important:**
- Never upload your `.env` file to GitHub.
- Never share your database password or JWT secret.
- Add `.env` to `.gitignore`.
- Use the correct environment variable names from your actual source code.

---

 🚀 Deployment

CareLoop is designed to be deployed using the following services:

| Component | Platform |
|---|---|
| Frontend | Vercel |
| Backend | Render |
| Database | MongoDB Atlas |
| Source Code | GitHub |

Deployment Process

1. Push the project code to GitHub.
2. Create a MongoDB Atlas database.
3. Deploy the server folder on Render.
4. Add backend environment variables.
5. Deploy the client folder on Vercel.
6. Add the backend API URL to the frontend environment settings.
7. Configure CORS with the correct frontend URL.
8. Test the live application.

GitHub integration allows automatic builds and deployments when new changes are pushed.

---

🔮 Future Improvements

Some features planned for future versions include:

- Doctor login and dashboard.
- Admin dashboard for managing users and doctors.
- Email notifications and appointment reminders.
- Online payment integration.
- Cloudinary integration for file storage.
- Redis caching for better performance.
- Stronger database protection against simultaneous double bookings.
- Improved API rate limiting.
- Better reporting and analytics.

---

🎓 Learning Outcomes

Building CareLoop helped me improve my full-stack development skills.

Through this project, I learned:

- How to build REST APIs using Node.js and Express.
- How to connect a backend with MongoDB using Mongoose.
- How to create and manage database models.
- How to implement JWT authentication.
- How to protect passwords using bcrypt.
- How to manage file uploads using Multer.
- How to validate user input.
- How to handle errors in backend applications.
- How to test APIs using Postman.
- How to deploy a full-stack application using Render and Vercel.

---

👨‍💻 Author

Nikhil Patil

Full Stack Web Developer

I enjoy building web applications and learning new technologies. CareLoop is one of my projects where I applied my frontend and backend development knowledge to solve a real-world problem.

- GitHub: https://github.com/Student-Nikhil
- LinkedIn: https://www.linkedin.com/in/nikhil-patil-b49076407

---
⭐ Support

If you like this project, consider giving it a ⭐ on GitHub.

Thank you for visiting CareLoop! ❤️

CareLoop – Making Doctor Appointments Simple and Convenient.
