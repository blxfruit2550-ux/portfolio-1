# Jayanth Lanka — Portfolio Website

A production-ready full-stack portfolio built with React.js, Node.js, Express.js, and MongoDB Atlas.

## 🚀 Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | React.js 18, Framer Motion, React Router v6 |
| Backend | Node.js, Express.js |
| Database | MongoDB Atlas |
| Frontend Hosting | Vercel (free) |
| Backend Hosting | Render (free) |
| Fonts | Space Grotesk + Inter + JetBrains Mono |

## 📁 Project Structure

```
portfolio/
├── frontend/                 # React app
│   ├── public/
│   │   └── index.html       # SEO meta tags
│   ├── src/
│   │   ├── components/
│   │   │   ├── Navbar.js    # Sticky nav + dark/light toggle
│   │   │   └── Footer.js
│   │   ├── pages/
│   │   │   ├── Home.js      # Animated hero + particle canvas
│   │   │   ├── About.js
│   │   │   ├── Skills.js    # Animated skill bars
│   │   │   ├── Projects.js  # API-fetched project cards
│   │   │   ├── Certifications.js
│   │   │   └── Contact.js   # MongoDB form submission
│   │   ├── App.js           # Router + ThemeContext
│   │   └── index.css        # Design tokens + global styles
│   ├── vercel.json
│   └── .env.example
│
└── backend/                  # Express API
    ├── models/
    │   ├── Contact.js
    │   ├── Project.js
    │   └── Certificate.js
    ├── routes/
    │   ├── contact.js        # POST /api/contact
    │   ├── projects.js       # GET /api/projects
    │   └── certifications.js # GET /api/certifications
    ├── server.js
    ├── render.yaml
    └── .env.example
```

## ⚙️ Local Setup

### Prerequisites
- Node.js v18+
- MongoDB Atlas account (free tier)

### Backend

```bash
cd backend
npm install
cp .env.example .env
# Fill in your MONGODB_URI in .env
npm run dev
# Runs on http://localhost:5000
```

### Frontend

```bash
cd frontend
npm install
cp .env.example .env
# Set REACT_APP_API_URL=http://localhost:5000
npm start
# Runs on http://localhost:3000
```

## 🌍 Deployment

### MongoDB Atlas Setup
1. Create free cluster at [mongodb.com/cloud/atlas](https://mongodb.com/cloud/atlas)
2. Create database user with read/write permissions
3. Whitelist IP `0.0.0.0/0` (allow all) for cloud hosting
4. Copy connection string → used as `MONGODB_URI`

### Backend → Render
1. Push `backend/` folder to a GitHub repo
2. Go to [render.com](https://render.com) → New Web Service
3. Connect repo, set build: `npm install`, start: `npm start`
4. Add environment variables:
   - `MONGODB_URI` = your Atlas connection string
   - `FRONTEND_URL` = your Vercel URL (after deploying frontend)
   - `NODE_ENV` = production
5. Deploy — note your Render URL

### Frontend → Vercel
1. Push `frontend/` folder to GitHub
2. Go to [vercel.com](https://vercel.com) → New Project
3. Import repo, framework: Create React App
4. Add environment variable:
   - `REACT_APP_API_URL` = your Render backend URL
5. Deploy

## 🔑 Environment Variables

### Backend `.env`
```
PORT=5000
MONGODB_URI=mongodb+srv://<user>:<pass>@cluster0.xxxxx.mongodb.net/portfolio
FRONTEND_URL=https://your-portfolio.vercel.app
NODE_ENV=production
```

### Frontend `.env`
```
REACT_APP_API_URL=https://your-backend.onrender.com
REACT_APP_EMAILJS_SERVICE_ID=your_service_id     # optional
REACT_APP_EMAILJS_TEMPLATE_ID=your_template_id   # optional
REACT_APP_EMAILJS_PUBLIC_KEY=your_public_key      # optional
```

## 📡 API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/health` | Health check |
| `GET` | `/api/projects` | Returns all projects (seeds on first call) |
| `GET` | `/api/certifications` | Returns all certifications (seeds on first call) |
| `POST` | `/api/contact` | Stores contact form submission |

### POST /api/contact
```json
{
  "name": "John Doe",
  "email": "john@example.com",
  "message": "Hello!"
}
```

## ✨ Features
- Dark / Light mode with localStorage persistence
- Particle canvas animation on hero
- Typewriter animation (react-type-animation)
- Framer Motion scroll-triggered animations
- Animated skill bars with percentage
- MongoDB-backed contact form with validation
- Rate limiting (5 contact submissions/hour)
- SEO meta tags on every page
- Fully responsive (mobile-first)
- Graceful fallback data if backend is down
- Accessible (ARIA labels, keyboard nav, focus styles)

## 🎨 Design System
- **Display font:** Space Grotesk
- **Body font:** Inter
- **Code font:** JetBrains Mono
- **Primary accent:** `#00D4FF` (electric cyan)
- **Background:** `#0A0F1E` (deep navy)
- **Card background:** `#111827`

## 📝 Customization
Update these files with your real data:
- `backend/routes/projects.js` → `seedProjects` array
- `backend/routes/certifications.js` → `seedCertificates` array
- `frontend/src/pages/Home.js` → hero text, stats
- `frontend/src/pages/About.js` → bio details
- `frontend/public/index.html` → meta tags
- Add your resume PDF as `frontend/public/Jayanth_Lanka_Resume.pdf`

## 📄 License
MIT — free to use and modify.
