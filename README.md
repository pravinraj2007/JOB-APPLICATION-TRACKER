<div align="center">

# JobTrack

### Your job search, organized in one workspace.

A career management application for tracking job applications, preparing for interviews, building resumes, and reviewing resume-to-job-description matches.

[![Stars](https://img.shields.io/github/stars/pravinraj2007/JOB-APPLICATION-TRACKER?style=for-the-badge&logo=github&color=yellow)](https://github.com/pravinraj2007/JOB-APPLICATION-TRACKER/stargazers)
[![Forks](https://img.shields.io/github/forks/pravinraj2007/JOB-APPLICATION-TRACKER?style=for-the-badge&logo=github)](https://github.com/pravinraj2007/JOB-APPLICATION-TRACKER/network/members)
[![Issues](https://img.shields.io/github/issues/pravinraj2007/JOB-APPLICATION-TRACKER?style=for-the-badge)](https://github.com/pravinraj2007/JOB-APPLICATION-TRACKER/issues)
[![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](LICENSE)

**React · Vite · Express · MongoDB**

[Explore the repository](https://github.com/pravinraj2007/JOB-APPLICATION-TRACKER) · [Report a bug](https://github.com/pravinraj2007/JOB-APPLICATION-TRACKER/issues/new) · [Request a feature](https://github.com/pravinraj2007/JOB-APPLICATION-TRACKER/issues/new)

</div>

---

## Overview

Job searching involves more than sending applications. You also need to keep track of progress, prepare for interviews, and tailor your resume to opportunities.

**JobTrack** brings those activities together in a single application.

## Features

| Area | What it provides |
| --- | --- |
| Application tracker | Add, update, and manage job applications and their statuses |
| Dashboard | View application activity and progress summaries |
| Saved jobs | Keep bookmarked opportunities organized |
| Resume builder | Create and manage resume content with a live preview |
| ATS resume analysis | Review a PDF/DOCX resume against a job description and see matched or missing keywords |
| Interview preparation | Browse questions, save questions, practise answers, and review feedback |
| Profile and settings | Manage profile details and account preferences |

> The ATS and interview feedback features provide automated guidance. Their scores should be treated as suggestions, not guarantees of hiring outcomes.

## Tech stack

- **Frontend:** React 18, Vite, React Router, Recharts, Lucide React
- **Backend:** Node.js and Express
- **Database:** MongoDB with Mongoose
- **Authentication:** JWT and bcrypt
- **Email:** Nodemailer (configure SMTP to enable email delivery)
- **Resume processing:** PDF parsing and DOCX text extraction

## Project structure

The runnable application is inside the `New folder/` directory.

```text
JOB-APPLICATION-TRACKER/
├── README.md
├── LICENSE
└── New folder/
    ├── package.json
    ├── .env.example
    ├── client/
    │   ├── package.json
    │   └── src/
    └── server/
        ├── package.json
        └── server.js
```

## Getting started

### Prerequisites

- Node.js 18 or later
- npm
- A running MongoDB instance (local or hosted)

### 1. Clone the repository

```bash
git clone https://github.com/pravinraj2007/JOB-APPLICATION-TRACKER.git
cd JOB-APPLICATION-TRACKER
```

### 2. Open the application directory

```bash
cd "New folder"
```

### 3. Install dependencies

```bash
npm install
```

### 4. Configure environment variables

Copy the example file:

**macOS / Linux**
```bash
cp .env.example .env
```

**Windows PowerShell**
```powershell
Copy-Item .env.example .env
```

Edit `.env` and provide your MongoDB connection string and a long, random JWT secret.

| Variable | Required | Description |
| --- | --- | --- |
| `PORT` | No | API port (defaults to `5001`) |
| `CLIENT_URL` | No | Frontend origin (defaults to `http://localhost:5173`) |
| `MONGODB_URI` | **Yes** | MongoDB connection string |
| `JWT_SECRET` | **Yes** | Secret used to sign authentication tokens |
| `EMAIL_HOST` | For email | SMTP host |
| `EMAIL_PORT` | For email | SMTP port |
| `EMAIL_SECURE` | For email | Whether SMTP uses a secure connection |
| `EMAIL_USER` | For email | SMTP username |
| `EMAIL_PASS` | For email | SMTP password or provider app password |
| `EMAIL_FROM` | For email | Sender email address |

Do not commit your real `.env` file or credentials.

### 5. Start the development servers

```bash
npm run dev
```

This starts the Vite frontend and Express API together.

- Frontend: http://localhost:5173
- API: http://localhost:5001

Useful commands:

```bash
npm run dev:client   # Start only the frontend
npm run dev:server   # Start only the API
npm run build        # Build the frontend
npm start            # Start the API (serves the built frontend when available)
```

## Screenshots

Screenshots of the actual running application will be added here. If you run the project and capture the dashboard, application tracker, and resume tools, please open an issue or pull request with the images.

## Contributing

Contributions, bug reports, and feature ideas are welcome.

1. Check the existing issues before starting substantial work.
2. Create a branch for your change.
3. Keep pull requests focused and describe how you tested them.
4. Never include secrets, personal data, or real user records in commits.

See [CONTRIBUTING.md](CONTRIBUTING.md) for the contribution workflow.

## Roadmap ideas

- Add verified screenshots and a hosted demo
- Improve automated test coverage
- Add accessibility checks and responsive UI testing
- Improve onboarding and setup validation

Have an idea? [Open a feature request](https://github.com/pravinraj2007/JOB-APPLICATION-TRACKER/issues/new).

## License

This project is distributed under the MIT License. See [LICENSE](LICENSE).

---

<div align="center">

If JobTrack is useful to you, consider giving the repository a ⭐. It helps other developers discover the project.

**Built to make the job-search process easier to manage.**

</div>
