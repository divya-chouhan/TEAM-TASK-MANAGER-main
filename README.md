# Dynamic MERN Portfolio Platform

A complete full-stack portfolio platform built with MongoDB, Express, React, Vite, and Node.js. It includes a public developer portfolio, protected admin dashboard, JWT authentication, database-managed content, Docker deployment, seed data, SEO assets, PWA manifest, and production-minded security middleware.

## Features

- Public portfolio: hero, about, skills, projects, experience, certifications, markdown blogs, services, testimonials, contact, footer.
- Admin dashboard: login/logout, protected routes, analytics cards, charts, activity logs, CRUD for projects, skills, blogs, experience, certificates, testimonials, settings, and messages.
- Backend: REST APIs, Mongoose models, bcrypt password hashing, JWT auth, role checks, validation, rate limiting, Helmet, CORS, Mongo sanitization, uploads, Cloudinary-ready image service, email notifications.
- Frontend: Vite React, Tailwind CSS, Framer Motion, React Query, Redux Toolkit UI state, React Hook Form, React Router, markdown rendering, responsive layouts, dark/light mode.
- Deployment: Docker, Docker Compose, Vercel, Netlify, Render, Railway, MongoDB Atlas, GitHub Actions.

## Folder Structure

```bash
portfolio-platform/
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── api/
│   │   ├── assets/
│   │   ├── components/
│   │   │   ├── common/
│   │   │   ├── layout/
│   │   │   ├── sections/
│   │   │   ├── dashboard/
│   │   │   └── ui/
│   │   ├── context/
│   │   ├── hooks/
│   │   ├── layouts/
│   │   ├── pages/
│   │   │   ├── public/
│   │   │   └── admin/
│   │   ├── routes/
│   │   ├── services/
│   │   ├── store/
│   │   ├── styles/
│   │   ├── utils/
│   │   ├── App.jsx
│   │   ├── main.jsx
│   │   └── index.css
│   ├── .env.example
│   ├── Dockerfile
│   ├── nginx.conf
│   ├── package.json
│   └── vite.config.js
├── backend/
│   ├── src/
│   │   ├── config/
│   │   ├── controllers/
│   │   ├── middleware/
│   │   ├── models/
│   │   ├── routes/
│   │   ├── services/
│   │   ├── utils/
│   │   ├── validations/
│   │   ├── seed/
│   │   ├── app.js
│   │   └── server.js
│   ├── uploads/
│   ├── .env.example
│   ├── Dockerfile
│   ├── package.json
│   └── nodemon.json
├── docker-compose.yml
├── railway.json
├── .github/workflows/ci.yml
├── .gitignore
├── README.md
└── LICENSE
```

## Local Setup

1. Install dependencies:

```bash
cd backend
npm install
cd ../frontend
npm install
```

2. Create environment files:

```bash
cp backend/.env.example backend/.env
cp frontend/.env.example frontend/.env
```

3. Set `backend/.env`:

```env
PORT=5000
NODE_ENV=development
MONGO_URI=mongodb+srv://user:password@cluster.mongodb.net/portfolio
JWT_SECRET=replace_with_a_long_random_secret
JWT_EXPIRE=7d
CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret
EMAIL_HOST=smtp.gmail.com
EMAIL_PORT=587
EMAIL_USER=your_email
EMAIL_PASS=your_password
CLIENT_URL=http://localhost:5173
```

4. Seed the database:

```bash
cd backend
npm run seed
```

Seeded admin account:

```text
Email: admin@portfolio.dev
Password: AdminPass123
```

5. Run locally:

```bash
cd backend
npm run dev
```

```bash
cd frontend
npm run dev
```

Frontend runs at `http://localhost:5173`. API runs at `http://localhost:5000`.

## Docker

Create `backend/.env`, then run:

```bash
docker compose up --build
```

Frontend: `http://localhost:3000`
Backend: `http://localhost:5000`

## API Documentation

### Auth

- `POST /api/auth/register`
- `POST /api/auth/login`
- `GET /api/auth/me`

### Content

- `GET /api/projects`
- `POST /api/projects`
- `PUT /api/projects/:id`
- `DELETE /api/projects/:id`
- `GET /api/skills`
- `POST /api/skills`
- `PUT /api/skills/:id`
- `DELETE /api/skills/:id`
- `GET /api/blogs`
- `GET /api/blogs/slug/:slug`
- `POST /api/blogs`
- `PUT /api/blogs/:id`
- `DELETE /api/blogs/:id`
- `GET /api/experience`
- `GET /api/certificates`
- `GET /api/testimonials`
- `GET /api/settings`
- `PUT /api/settings`

Admin write routes require `Authorization: Bearer <token>`.

### Contact and Analytics

- `POST /api/contact`
- `GET /api/contact`
- `PUT /api/contact/:id`
- `POST /api/analytics/visit`
- `GET /api/analytics/dashboard`
- `POST /api/upload`

## Database Models

Models included: `User`, `Project`, `Skill`, `Experience`, `Certificate`, `Blog`, `Contact`, `Testimonial`, `Settings`, `ActivityLog`, and `Visitor`.

## Deployment

### Frontend on Vercel

- Import `frontend/` as the project root.
- Set `VITE_API_BASE_URL=https://your-api-domain.com/api`.
- Build command: `npm run build`.
- Output directory: `dist`.

### Frontend on Netlify

- Import `frontend/`.
- `netlify.toml` handles build and SPA redirects.
- Set `VITE_API_BASE_URL`.

### Backend on Render

- Use `backend/render.yaml` or create a Web Service with root `backend/`.
- Add environment variables from `backend/.env.example`.
- Set `NODE_ENV=production`.

### Backend on Railway

- Use the included `railway.json`.
- Add the same backend environment variables.

### MongoDB Atlas

- Create a cluster.
- Add your IP address or deployment provider access.
- Create a database user.
- Set `MONGO_URI` in backend environment variables.

## Screenshots

Add screenshots to `frontend/public/screenshots/` after your first deployment:

- `home.png`
- `projects.png`
- `admin-dashboard.png`

## Notes

- Local shadcn-style primitives live in `frontend/src/components/ui`.
- Uploaded images use local `uploads/` in development and Cloudinary when Cloudinary variables are configured.
- The frontend includes `robots.txt`, `sitemap.xml`, OpenGraph tags, and PWA manifest.
