# Job‑Portal

A **MERN stack Job Portal** application with separate **frontend** and **backend** directories.  
It provides features for job seekers to browse/apply for jobs and recruiters to post/manage job listings.

---

##  Table of Contents

- [Overview](#overview)  
- [Features](#features)  
- [Tech Stack](#tech-stack)  
- [Prerequisites](#prerequisites)  
- [Setup & Installation](#setup--installation)  
- [Project Structure](#project-structure)  
- [Usage](#usage)  
- [Contributing](#contributing)  
- [License](#license)  
- [Contact](#contact)

---

## Overview

This repository contains a complete MERN stack job portal with:  
- **Frontend** built in React  
- **Backend** built in Node.js & Express  
- **Database** powered by MongoDB  
- **Authentication** handled via JWT  

---

## Features

- **User Authentication** (Sign up, login, JWT-based sessions)  
- **Job Listings** (Browse, search, filter jobs)  
- **Job Applications** (Apply, track status)  
- **Recruiter Dashboard** (Post and manage jobs)  
- **Admin Panel** (optional, manage users and jobs)  

---

## Tech Stack

| Component     | Technology                  |
|---------------|-----------------------------|
| Frontend      | React + React Router + Axios|
| Styling       | Tailwind CSS / Bootstrap    |
| Backend       | Node.js + Express           |
| Database      | MongoDB + Mongoose          |
| Authentication| JWT (JSON Web Tokens)       |

---

## Prerequisites

Ensure you have installed:
- [Node.js](https://nodejs.org/) (v14 or later)
- npm or yarn
- [MongoDB](https://www.mongodb.com/try/download/community) (local or cloud via MongoDB Atlas)

---

## Setup & Installation

### 1. Clone the repository
```bash
git clone https://github.com/Kusum-Mishra/Job-Portal.git
cd Job-Portal
```

### 2. Backend Setup
```bash
cd backend
npm install
```

Create a `.env` file inside `backend/` with:
```
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_secret_key
```

Run the backend:
```bash
npm start
```

### 3. Frontend Setup
```bash
cd ../frontend
npm install
```

(Optional) Create a `.env` file inside `frontend/` with:
```
REACT_APP_API_URL=http://localhost:5000
```

Run the frontend:
```bash
npm start
```

Access the app at `http://localhost:3000`.

---

## Project Structure

```
Job-Portal/
├── backend/
│   ├── controllers/
│   ├── models/
│   ├── routes/
│   ├── .env
│   └── server.js
├── frontend/
│   ├── public/
│   ├── src/
│   └── package.json
└── README.md
```

---

## Usage

- **Job Seeker**: Register/login, browse jobs, apply to listings.  
- **Recruiter**: Post jobs, view applications.  
- **Admin (if enabled)**: Manage all users and jobs.

---

## Contributing

1. Fork the repository  
2. Create your branch (`git checkout -b feature/your-feature`)  
3. Commit changes (`git commit -m "Add feature"`)  
4. Push to your branch (`git push origin feature/your-feature`)  
5. Open a Pull Request  

---

## License

This project is licensed under the **MIT License**.

---

## Contact

**Kusum Mishra**  
- GitHub: [Kusum-Mishra](https://github.com/Kusum-Mishra)  
- Email: kusummishra5678@gmail.com  
