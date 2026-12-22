# COLLABO
### Where Creators Meet the Right Editors.

**COLLABO** is a video collaboration platform that connects content creators with video editors, providing a dedicated space to discover talent, collaborate on projects, share feedback, and manage the video editing workflow.

---

## About the Project

In today's digital world, video content plays an important role in social media, marketing, entertainment, and communication.

Content creators often struggle to find suitable video editors who understand their creative vision. At the same time, talented video editors need opportunities to showcase their skills and connect with potential clients.

**COLLABO aims to bridge this gap** by bringing creators and editors together on one platform.

It provides a collaborative environment where creators can find editing talent and editors can explore opportunities to showcase their creativity.

## Problem Statement

- Finding suitable and reliable video editors can be time-consuming.
- Creators may struggle to communicate their editing requirements.
- Independent editors need a platform to showcase their portfolios.
- Managing projects, communication, files, and revisions across multiple platforms can become difficult.

## Our Solution

COLLABO provides a centralized platform that simplifies the creator-editor collaboration process.

It aims to make discovering talent, managing editing projects, and communicating throughout the editing workflow easier and more organized.

---

## Key Features

### For Creators
- Discover and explore video editors.
- View editor profiles and portfolios.
- Create video editing projects.
- Share project requirements.
- Connect and collaborate with editors.
- Manage project-related activities.

### For Editors
- Create and manage professional profiles.
- Showcase editing skills and portfolios.
- Explore available projects.
- Apply for suitable opportunities.
- Collaborate with content creators.

### Platform Features
- User authentication and authorization.
- Role-based user experiences.
- Real-time communication capabilities.
- File and media management.
- Project management.
- Notifications and updates.
- AI-powered functionality.

*Note: Features may vary according to the current implementation of the project.*

---

## Technology Stack

### Frontend

| Technology | Purpose |
|---|---|
| React.js | Building user interfaces |
| Vite | Frontend development and build tool |
| Tailwind CSS | Styling and responsive design |
| React Router | Client-side navigation |
| Axios | API communication |
| Lucide React | Icons |
| Socket.IO Client | Real-time communication |

### Backend

| Technology | Purpose |
|---|---|
| Node.js | JavaScript runtime |
| Express.js | Backend framework |
| MongoDB | Database |
| Mongoose | Database modeling |
| JWT | Authentication |
| Bcrypt | Password hashing |
| Socket.IO | Real-time communication |
| Multer | File upload handling |
| Zod | Data validation |

### Third-Party Integrations

- Google OAuth – Authentication integration.
- ImageKit – Image and media management.
- Groq AI – AI-powered functionality.
- Nodemailer – Email communication.

---

## System Architecture

COLLABO follows a client-server architecture in which the frontend communicates with the backend through APIs.

```text
             ┌──────────────────────┐
             │        USERS         │
             │   Creator / Editor   │
             └──────────┬───────────┘
                        │
                        ▼
             ┌──────────────────────┐
             │    REACT FRONTEND    │
             │    Vite + Tailwind   │
             └──────────┬───────────┘
                        │
                   HTTP / REST API
                        │
                        ▼
             ┌──────────────────────┐
             │     NODE.JS API      │
             │     Express.js       │
             └──────────┬───────────┘
                        │
             ┌──────────┼───────────┐
             │          │           │
             ▼          ▼           ▼
         MongoDB     Socket.IO   External
         Database    Real-time   Services
                     Events
```

---

## Project Structure

```text
COLLABO/
│
├── backend/
│   ├── src/
│   │   ├── config/
│   │   ├── controllers/
│   │   ├── middleware/
│   │   ├── models/
│   │   ├── routes/
│   │   └── services/
│   │
│   ├── .env.example
│   └── package.json
│
├── frontend/
│   ├── src/
│   ├── public/
│   ├── .env.example
│   └── package.json
│
├── .gitignore
├── package.json
├── vercel.json
├── changes.md
└── README.md
```

---

# Getting Started

Follow these instructions to set up and run COLLABO on your local machine.

## Prerequisites

Before starting, make sure you have installed:

1. **Node.js and npm** – To run the frontend and backend.
2. **Git** – To clone the repository.
3. **MongoDB** – To provide database connectivity.
4. Required third-party service credentials for the integrations you want to use.

## 1. Clone the Repository

Open your terminal and execute:

```bash
git clone https://github.com/shravani2008/collabo.git
```

Navigate to the project directory:

```bash
cd collabo
```

## 2. Install Dependencies

Install backend dependencies:

```bash
cd backend
npm install
```

Install frontend dependencies:

```bash
cd ../frontend
npm install
```

Return to the project root:

```bash
cd ..
```

## 3. Configure Environment Variables

The project requires environment variables for database connectivity, authentication, and third-party integrations.

### Backend Configuration

Navigate to the backend folder:

```bash
cd backend
```

Create your local environment file.

**Windows PowerShell:**

```powershell
Copy-Item .env.example .env
```

**macOS / Linux:**

```bash
cp .env.example .env
```

Open the `.env` file and provide your own credentials.

Configure the required values for:

- MongoDB connection.
- JWT and authentication secrets.
- Google OAuth credentials.
- ImageKit credentials.
- Groq API key.
- Email service configuration, if required.

Use the variable names provided in the backend configuration and `.env.example` file.

### Frontend Configuration

Navigate to the frontend folder:

```bash
cd ../frontend
```

Create your local environment file.

**Windows PowerShell:**

```powershell
Copy-Item .env.example .env
```

**macOS / Linux:**

```bash
cp .env.example .env
```

Configure the frontend API URL and any other required frontend environment variables using the names specified in the frontend configuration.

**Important:** Never upload your `.env` files or expose private API keys, passwords, or database credentials on GitHub.

---

## 4. Run the Application

COLLABO requires the frontend and backend to run simultaneously.

Open two separate terminals from the project root.

### Terminal 1 – Start Backend

```bash
npm run backend
```

### Terminal 2 – Start Frontend

```bash
npm run frontend
```

The frontend development server will display its local URL in the terminal, usually:

```text
http://localhost:5173
```

Open the displayed URL in your browser to access COLLABO.

Keep both terminals running while using the application.

---

## Available Scripts

Run these commands from the project root:

| Command | Description |
|---|---|
| `npm run frontend` | Starts the frontend development server |
| `npm run backend` | Starts the backend development server |
| `npm run build` | Builds the frontend for production |
| `npm run preview` | Previews the production frontend build |

---

## Security Guidelines

- Never commit `.env` files to GitHub.
- Never expose API keys, passwords, or private credentials.
- Each developer should configure their own environment variables.
- Keep database credentials secure.
- Do not share private third-party service credentials.

---

## Future Enhancements

Potential areas for further development include:

- Enhanced creator-editor matching.
- Improved project management workflows.
- Advanced collaboration capabilities.
- Enhanced media management.
- Additional AI-powered features.

---

## Contributors

COLLABO is developed as a collaborative full-stack development project.

We appreciate everyone who contributes ideas, improvements, and feedback to the project.

---

## Repository

**GitHub:** https://github.com/shravani2008/collabo

---

### COLLABO
**Where Creators Meet the Right Editors.**

*Connecting creativity with collaboration.*
