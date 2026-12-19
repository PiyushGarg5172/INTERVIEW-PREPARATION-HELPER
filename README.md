# InterView Helper

**Author:** PIYUSH GARG

This repository contains a full-stack interview preparation app with:
- `Backend/`: Node.js + Express API
- `Frontend/`: React + Vite SPA

## What this project does

This project helps job applicants prepare for interviews by providing:
- User registration and login with JWT-based authentication
- Resume upload and interview report generation
- AI-powered interview report creation using Gemini/OpenAI
- Secure backend API and protected frontend routes
- User profile access, report history, and PDF generation


### Backend service settings
- Root Directory: `Backend`
- Build Command: `npm install`
- Start Command: `npm start`
- Environment: `Node`

#### Backend environment variables
- `MONGO_URI` — MongoDB connection string
- `JWT_SECRET` — JWT signing secret
- `GEMINI_API_KEY` — Gemini/OpenAI API key
- `CORS_ORIGIN` — Frontend URL, e.g. `https://<your-frontend>.onrender.com`
- `NODE_ENV` — `production`

### Frontend service settings
- Root Directory: `Frontend`
- Build Command: `npm install && npm run build`
- Publish Directory: `dist`
- Environment: `Static Site`

#### Frontend environment variables
- `VITE_API_BASE_URL` — backend URL, e.g. `https://<your-backend>.onrender.com`

### Notes for auth cookies
The backend now uses secure cross-site cookies for auth:
- `httpOnly: true`
- `secure: true` in production
- `sameSite: none`

This is required because the frontend and backend will run on different Render domains.

### Render manifest
A `render.yaml` file is included at the repository root to define both services.

## Local development

### Backend
```bash
cd Backend
npm install
npm run dev
```

### Frontend
```bash
cd Frontend
npm install
npm run dev
```

## Screenshots

Use the images in the `IMAGES/` folder to preview the app pages:

- **Home**: ![Home](IMAGES/Home.png)
- **Login**: ![Login](IMAGES/Login.png)
- **Register**: ![Register](IMAGES/Register.png)
- **Recent Reports**: ![Recent Reports](IMAGES/Recent.png)
- **Interview Report**: ![Interview Report](IMAGES/Report.png)
