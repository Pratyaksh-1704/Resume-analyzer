# Resume Analyzer

A full-stack AI career assistant for reviewing resumes, matching them to job descriptions, building resumes, and drafting cover letters.

## Features

- Firebase email/password authentication
- PDF and DOCX upload and text extraction
- Gemini-powered resume feedback and job matching
- Resume generation with downloadable PDF output
- Cover-letter drafting
- Firestore-backed resume and generated-document records

## Stack

- React, TypeScript, Vite, Tailwind CSS
- Express and TypeScript
- Firebase Authentication, Firebase Admin, and Firestore
- Google Gemini API
- `pdf-parse`, Mammoth, Multer, and `pdf-lib`

## Requirements

- Node.js and npm
- A Firebase project with Authentication and Firestore enabled
- A Google Gemini API key
- Firebase Admin service-account credentials for the backend

## Configuration

Create a root `.env` for the frontend:

```dotenv
VITE_FIREBASE_API_KEY=
VITE_FIREBASE_AUTH_DOMAIN=
VITE_FIREBASE_PROJECT_ID=
VITE_FIREBASE_STORAGE_BUCKET=
VITE_FIREBASE_MESSAGING_SENDER_ID=
VITE_FIREBASE_APP_ID=
# Optional when frontend and API are deployed on separate origins.
VITE_API_BASE_URL=
```

Create `backend/.env` for the API:

```dotenv
PORT=3001
GEMINI_API_KEY=
FIREBASE_SERVICE_ACCOUNT_JSON=
# Optional: comma-separated allowed frontend origins for cross-origin deployments.
FRONTEND_URL=
# Optional: use a named Firestore database instead of (default).
FIRESTORE_DATABASE_ID=
```

For deployment, provide the Firebase service account as `FIREBASE_SERVICE_ACCOUNT_JSON` or `FIREBASE_SERVICE_ACCOUNT_BASE64`. Never commit credentials or `.env` files.

## Run locally

Install and start the frontend:

```bash
npm install
npm run dev
```

In another terminal, install and start the backend:

```bash
cd backend
npm install
npm run dev
```

The frontend runs at `http://localhost:5173`; the API runs at `http://localhost:3001`.

## Deploy on Vercel

The root `vercel.json` configures the Vite frontend and Express API as Vercel services. Import this repository into Vercel, set the required frontend and backend environment variables in the project settings, and deploy. When frontend and backend share the Vercel project, leave `VITE_API_BASE_URL` unset so API requests use the same-origin `/api` routes.

## Tests

Backend Jest and Supertest suites are in `backend/src/tests`. Run them with:

```bash
cd backend
npm test
```

## License

No license file is currently included.
