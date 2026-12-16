<div align="center">

# JobTrack

### Keep your job search organized, focused, and moving forward.

A full-stack career workspace for tracking job applications, building resumes, reviewing resume-to-job keyword matches, and practising interview questions.

[![CI](https://github.com/pravinraj2007/JOB-APPLICATION-TRACKER/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/pravinraj2007/JOB-APPLICATION-TRACKER/actions/workflows/ci.yml)
[![Stars](https://img.shields.io/github/stars/pravinraj2007/JOB-APPLICATION-TRACKER?style=flat&logo=github)](https://github.com/pravinraj2007/JOB-APPLICATION-TRACKER/stargazers)
[![Forks](https://img.shields.io/github/forks/pravinraj2007/JOB-APPLICATION-TRACKER?style=flat)](https://github.com/pravinraj2007/JOB-APPLICATION-TRACKER/network/members)
[![Issues](https://img.shields.io/github/issues/pravinraj2007/JOB-APPLICATION-TRACKER?style=flat)](https://github.com/pravinraj2007/JOB-APPLICATION-TRACKER/issues)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

**React · Vite · Express · Node.js · MongoDB**

[🌐 Live API](https://job-application-tracker-3-f96p.onrender.com/) · [Getting started](#-getting-started) · [Features](#-features) · [Contributing](CONTRIBUTING.md) · [Report a bug](https://github.com/pravinraj2007/JOB-APPLICATION-TRACKER/issues/new?template=bug_report.yml)

</div>

---

## The problem

A job search often means juggling application links, company details, interview dates, resume versions, and preparation notes across multiple tools.

**JobTrack brings the workflow into one place** so you can keep track of opportunities and prepare for the next step with less friction.

## ✨ Features

| Area | What it helps you do |
| --- | --- |
| **Application tracking** | Save job details, update application statuses, and keep notes and follow-up information together. |
| **Dashboard** | Review your application activity and progress. |
| **Resume builder** | Create and edit resume sections, then preview and export your resume. |
| **Resume-to-job analysis** | Compare resume text with a job description and review keyword matches, missing terms, and improvement suggestions. Supports PDF and DOCX uploads. |
| **Interview preparation** | Browse and filter practice questions, save questions, and record answers for structured feedback. |
| **Account and profile** | Register, verify accounts through configured email, sign in, and manage profile information. |

> **About resume analysis:** The current analysis is rule- and keyword-based guidance. It is not an official ATS score and does not guarantee interviews or employment.

> **About interview feedback:** Feedback is a lightweight practice aid based on the application's evaluation criteria, not a substitute for a human interviewer.

## 🧰 Tech stack

- **Frontend:** React 18, Vite, React Router, Recharts, Lucide React
- **Backend:** Node.js, Express
- **Database:** MongoDB with Mongoose
- **Authentication:** JSON Web Tokens and bcryptjs
- **Email:** Nodemailer with SMTP configuration
- **Resume files:** PDF parsing and DOCX text extraction

## 📁 Project structure

```text
JOB-APPLICATION-TRACKER/
├── .github/
│   └── workflows/
│       └── ci.yml
├── README.md
├── CONTRIBUTING.md
├── CODE_OF_CONDUCT.md
├── SECURITY.md
├── LICENSE
└── New folder/
    ├── package.json
    ├── .env.example
    ├── client/
    │   ├── package.json
    │   ├── index.html
    │   └── src/
    └── server/
        ├── package.json
        └── server.js
```

## 🚀 Getting started

### Prerequisites

- Node.js 18 or later
- npm
- A MongoDB database (local MongoDB or MongoDB Atlas)

### 1. Clone the repository

```bash
git clone https://github.com/pravinraj2007/JOB-APPLICATION-TRACKER.git
cd JOB-APPLICATION-TRACKER
```

### 2. Open the application directory

The application and its npm workspaces are inside `New folder/`.

```bash
cd "New folder"
```

### 3. Install dependencies

```bash
npm install
```

### 4. Configure environment variables

Create your local environment file from the example.

**Windows PowerShell**
```powershell
Copy-Item .env.example .env
```

**macOS / Linux**
```bash
cp .env.example .env
```

Open `.env` and set at least your MongoDB connection string:

```env
PORT=5001
CLIENT_URL=http://localhost:5173
MONGODB_URI=mongodb+srv://<username>:<password>@<cluster-host>/jobtrack?retryWrites=true&w=majority
JWT_SECRET=replace_with_a_long_random_secret
```

Use the actual connection string from your MongoDB Atlas cluster. URL-encode special characters in the database password when required.

Email delivery is optional for local startup, but email verification and password-reset email features need valid SMTP settings:

```env
EMAIL_HOST=smtp.gmail.com
EMAIL_PORT=587
EMAIL_SECURE=false
EMAIL_USER=your_email@gmail.com
EMAIL_PASS=your_email_app_password
EMAIL_FROM=your_email@gmail.com
```

| Variable | Purpose |
| --- | --- |
| `PORT` | Backend port (defaults to `5001`). |
| `CLIENT_URL` | Frontend origin used for CORS and email links. |
| `MONGODB_URI` | **Required.** MongoDB connection string. |
| `JWT_SECRET` | Secret used to sign authentication tokens. Set a long, unique value; never use a demo value in production. |
| `EMAIL_HOST`, `EMAIL_PORT`, `EMAIL_SECURE` | SMTP server settings. |
| `EMAIL_USER`, `EMAIL_PASS`, `EMAIL_FROM` | SMTP credentials and sender address. |

**Keep secrets safe:** `.env` is ignored by Git. Never commit database passwords, JWT secrets, SMTP credentials, or real user data. Only commit the placeholder `.env.example`.

### 5. Start the application

From inside `New folder/`:

```bash
npm run dev
```

The root script starts the frontend and backend together.

| Service | Local URL |
| --- | --- |
| Frontend | http://localhost:5173 |
| Backend API | http://localhost:5001 |

### Useful commands

Run these from `New folder/`:

| Command | Description |
| --- | --- |
| `npm run dev` | Start frontend and backend together. |
| `npm run dev:client` | Start only the Vite frontend. |
| `npm run dev:server` | Start only the Express backend. |
| `npm run build` | Build the frontend for production. |
| `npm start` | Start the backend server. |

## 🌐 Live deployment

The JobTrack backend API is deployed on Render and responds at:

**[Open JobTrack Live API](https://job-application-tracker-3-f96p.onrender.com/)**

The URL currently confirms that the backend service is running. It is an API endpoint, not yet a verified hosted React frontend demo. The frontend demo link and real application screenshots will be added here once the frontend is deployed and tested.

## 🛣️ Roadmap

- [x] Deploy the backend API on Render\n- [ ] Deploy and verify the hosted React frontend demo
- [ ] Add real screenshots for the dashboard and main workflows
- [ ] Expand automated tests for frontend and backend
- [ ] Add deployment guides and production configuration checks
- [ ] Improve accessibility and responsive UI coverage

Have an idea? [Open a feature request](https://github.com/pravinraj2007/JOB-APPLICATION-TRACKER/issues/new?template=feature_request.yml).

## 🤝 Contributing

Contributions, bug reports, and thoughtful feature suggestions are welcome.

1. Read [CONTRIBUTING.md](CONTRIBUTING.md).
2. Check existing [issues](https://github.com/pravinraj2007/JOB-APPLICATION-TRACKER/issues) before starting.
3. Create a focused branch and submit a pull request with a clear description.
4. Include relevant test results and screenshots for UI changes.

Please also review the [Code of Conduct](CODE_OF_CONDUCT.md) and [Security Policy](SECURITY.md).

## 📄 License

JobTrack is released under the [MIT License](LICENSE).

---

<div align="center">

If JobTrack is useful to you, consider giving the repository a ⭐. Genuine stars from developers who find the project useful help others discover it.

**Built to make the job-search process easier to manage.**

</div>
