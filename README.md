# Job Portal Backend

A REST API backend for a job portal, built with Node.js, Express, and MongoDB. It supports two user roles — **employers**, who post and manage jobs and review applicants, and **employees**, who browse jobs and apply to them — with JWT-based authentication and role-based authorization.

## Features

- User registration and login with passwords hashed using bcryptjs
- JWT authentication (Bearer token) protecting all job and application routes
- Role-based access control: employer-only and employee-only endpoints
- Employers can create, update, and delete job postings
- Employees can view all jobs, view a single job, and apply to a job
- Employees can track their own applications
- Employers can view applicants for their jobs and update application status (`applied`, `shortlisted`, `interview`, `selected`, `rejected`)
- Centralised error-handling middleware

## Tech Stack

- **Runtime:** Node.js (ES modules)
- **Framework:** Express 5
- **Database:** MongoDB with Mongoose
- **Authentication:** JSON Web Tokens (`jsonwebtoken`), bcryptjs
- **Other:** CORS, dotenv

## Project Structure

```
Job-Portal-Backend/
├── config/
│   └── connection.js        # MongoDB connection
├── controllers/
│   ├── userController.js        # Register / login
│   ├── jobController.js         # Job CRUD
│   └── applicationConntroller.js # Applications
├── middleware/
│   ├── jwtMiddleware.js     # Verifies Bearer token
│   ├── roleMiddleware.js    # Employer / employee checks
│   └── errorMiddleware.js   # Error handling
├── models/
│   ├── userSchema.js
│   ├── jobSchema.js
│   └── applicationSchema.js
├── routes/
│   └── routes.js            # All API routes
├── app.js                   # Express app setup
└── server.js                # Entry point
```

## Getting Started

### Prerequisites

- Node.js installed
- A MongoDB database (local or MongoDB Atlas)

### Installation

```bash
git clone https://github.com/Kannan-01/Job-Portal-Backend.git
cd Job-Portal-Backend
npm install
```

### Environment Variables

Create a `.env` file in the project root:

```env
PORT=5000
MONGO_URI=<your MongoDB connection string>
JWT_SECRET=<your JWT secret>
```

### Run

```bash
npm run dev     # development (nodemon)
npm start       # production
```

The API runs at `http://localhost:5000` by default. Visiting `/` returns a health-check message confirming the API is running.

## API Endpoints

| Method | Endpoint | Access | Description |
| --- | --- | --- | --- |
| POST | `/register` | Public | Register a new user (employee/employer) |
| POST | `/login` | Public | Login and receive a JWT |
| POST | `/createJob` | Employer | Create a job posting |
| GET | `/viewjobs` | Logged in | List all jobs |
| GET | `/viewjob/:id` | Logged in | View a single job |
| PATCH | `/employer/jobs/:id` | Employer | Update a job posting |
| DELETE | `/employer/jobs/:id` | Employer | Delete a job posting |
| POST | `/employee/jobs/:id/apply` | Employee | Apply to a job |
| GET | `/employee/applications` | Employee | View my applications |
| GET | `/employer/jobs/:jobId/applications` | Employer | View applicants for a job |
| PATCH | `/employer/applications/:id/status` | Employer | Update an application's status |

Protected routes expect the token in the `Authorization: Bearer <token>` header.

## Author

**Kannan** — [github.com/Kannan-01](https://github.com/Kannan-01)
