<div align="center">

# JobTrack

### Your job search, organized in one workspace.

Track applications, prepare for interviews, build resumes, and compare your resume with job descriptions — all from one career workspace.

[![CI](https://github.com/pravinraj2007/JOB-APPLICATION-TRACKER/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/pravinraj2007/JOB-APPLICATION-TRACKER/actions/workflows/ci.yml)
[![Stars](https://img.shields.io/github/stars/pravinraj2007/JOB-APPLICATION-TRACKER?style=for-the-badge&logo=github&color=yellow)](https://github.com/pravinraj2007/JOB-APPLICATION-TRACKER/stargazers)
[![Forks](https://img.shields.io/github/forks/pravinraj2007/JOB-APPLICATION-TRACKER?style=for-the-badge&logo=github)](https://github.com/pravinraj2007/JOB-APPLICATION-TRACKER/network/members)
[![Issues](https://img.shields.io/github/issues/pravinraj2007/JOB-APPLICATION-TRACKER?style=for-the-badge)](https://github.com/pravinraj2007/JOB-APPLICATION-TRACKER/issues)
[![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](LICENSE)

**React 18 · Vite · Node.js · Express · MongoDB**

[Explore the project](https://github.com/pravinraj2007/JOB-APPLICATION-TRACKER) · [Report a bug](https://github.com/pravinraj2007/JOB-APPLICATION-TRACKER/issues/new) · [Request a feature](https://github.com/pravinraj2007/JOB-APPLICATION-TRACKER/issues/new)

</div>

---

## Why JobTrack?

A job search can quickly become difficult to manage: applications are spread across websites, interview preparation lives in separate notes, and resumes need to be tailored for different roles.

**JobTrack brings these activities together** so you can keep your search organized and follow your progress in one place.

## Features

| Feature | What you can do |
| --- | --- |
| **Job application tracker** | Add applications, update their details, and follow their status. |
| **Dashboard** | Get an overview of your application activity and progress. |
| **Saved jobs** | Keep interesting opportunities in one organized list. |
| **Resume builder** | Create and edit resume content with a live preview. |
| **ATS-style resume analysis** | Compare a PDF or DOCX resume with a job description and review matched or missing keywords. |
| **Interview preparation** | Explore questions, save them, practise answers, and review feedback. |
| **Profile and settings** | Manage your profile information and account preferences. |

> **Note:** Resume matching and automated feedback are guidance tools. Their results are not a guarantee of ATS performance, interviews, or hiring outcomes.

## Tech stack

- **Frontend:** React 18, Vite, React Router, Recharts, Lucide React
- **Backend:** Node.js, Express
- **Database:** MongoDB, Mongoose
- **Authentication:** JSON Web Tokens (JWT), bcryptjs
- **Email:** Nodemailer with SMTP configuration
- **Resume processing:** PDF parsing and DOCX text extraction

## Project structure

The application source is located in `New folder/`.

```text
JOB-APPLICATION-TRACKER/
├── README.md
├── CONTRIBUTING.md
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

## Run locally

### Prerequisites

- Node.js 18 or later
- npm
- MongoDB running locally or through a hosted provider

### 1. Clone the repository

```bash
git clone https://github.com/pravinraj2007/JOB-APPLICATION-TRACKER.git
cd JOB-APPLICATION-TRACKER
```

### 2. Open the application folder

```bash
cd "New folder"
```

### 3. Install dependencies

```bash
npm install
```

### 4. Configure environment variables

Create your local `.env` file from the example.

**macOS / Linux**
```bash
cp .env.example .env
```

**Windows PowerShell**
```powershell
Copy-Item .env.example .env
```

Open `.env` and configure the values:

| Variable | Required? | Purpose |
| --- | --- | --- |
| `PORT` | Optional | Backend port. Defaults to `5001`. |
| `CLIENT_URL` | Optional | Frontend origin. Defaults to `http://localhost:5173`. |
| `MONGODB_URI` | **Required** | MongoDB connection string. |
| `JWT_SECRET` | Recommended | Long, random secret for signing authentication tokens. |
| `EMAIL_HOST` | Optional | SMTP server hostname. |
| `EMAIL_PORT` | Optional | SMTP server port. |
| `EMAIL_SECURE` | Optional | Set to `true` when your SMTP provider requires a secure connection. |
| `EMAIL_USER` | Optional | SMTP username. |
| `EMAIL_PASS` | Optional | SMTP password or provider app password. |
| `EMAIL_FROM` | Optional | Sender email address. |

MongoDB is required for the backend to start. SMTP settings are needed for email delivery features. Use your own credentials and never commit your real `.env` file.

### 5. Start the app

From inside `New folder/`, run:

```bash
npm run dev
```

This starts the Vite frontend and Express backend together.

- **Frontend:** http://localhost:5173
- **Backend API:** http://localhost:5001

### Useful commands

| Command | Purpose |
| --- | --- |
| `npm run dev` | Start frontend and backend together. |
| `npm run dev:client` | Start only the frontend. |
| `npm run dev:server` | Start only the backend. |
| `npm run build` | Build the frontend for production. |
| `npm start` | Start the backend server. |

## Project preview

The image below is a **conceptual UI mockup** to illustrate the planned JobTrack experience. It is not a screenshot of the running application.

<div align="center">
  <img src="download.png" alt="JobTrack conceptual dashboard and feature preview" width="100%" />
</div>

*Actual application screenshots will be added when available.*

## Contributing

Contributions, bug reports, and feature suggestions are welcome!

Please read [CONTRIBUTING.md](CONTRIBUTING.md) for the development workflow and pull request checklist. See the [Code of Conduct](CODE_OF_CONDUCT.md) and [Security Policy](SECURITY.md) before participating or reporting a vulnerability. You can also browse [open issues](https://github.com/pravinraj2007/JOB-APPLICATION-TRACKER/issues) or [create a feature request](https://github.com/pravinraj2007/JOB-APPLICATION-TRACKER/issues/new).

## Roadmap

- [ ] Add verified product screenshots
- [ ] Publish a hosted demo
- [x] Add automated frontend production-build checks with GitHub Actions
- [ ] Expand automated test coverage
- [ ] Add accessibility and responsive UI checks
- [ ] Improve onboarding and setup validation

Have an idea? Open a [feature request](https://github.com/pravinraj2007/JOB-APPLICATION-TRACKER/issues/new).

## License

Distributed under the [MIT License](LICENSE).

---

<div align="center">

If JobTrack is useful to you, please consider giving the repository a ⭐. A genuine star helps more developers discover the project.

**Built to make the job-search process easier to manage.**

</div>
