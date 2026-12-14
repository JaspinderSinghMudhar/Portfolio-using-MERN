# Portfolio using MERN

My personal portfolio, rebuilt from WordPress as a full-stack **MERN** app: a React front end with animated [React Bits](https://reactbits.dev/) components, backed by an Express API and a MongoDB Atlas database.

**Live site:** https://portfolio-react-cym6.onrender.com/
**Original WordPress site:** https://jaspinder-singh.com/

![Portfolio full-page desktop preview](https://raw.githubusercontent.com/JaspinderSinghMudhar/Portfolio-using-MERN/refs/heads/main/Portfolio/public/page.png)

## Demo

A 44-second walkthrough of the live site: hero, technologies, about, experience, the 3D project sphere and the multi-step contact form.

<video controls src="https://github.com/JaspinderSinghMudhar/Portfolio-using-MERN/raw/refs/heads/main/Portfolio/public/demo.mp4" title="ttps://github.com/JaspinderSinghMudhar/Portfolio-using-MERN/raw/refs/heads/main/Portfolio/public/demo.mp4"></video>

## About

I'm Jaspinder Singh, a Web Developer and UI & UX Designer. This project is the second version of my portfolio. It keeps my content (projects, experience, contact form) but replaces the WordPress theme with custom code, so the site is fast, fully animated and entirely under my control.

Projects and contact-form messages live in MongoDB. The React app fetches them through a small REST API, and the same Express server serves the built React app in production, so the whole thing deploys as a single service.

## Features

- **Animated hero** with an interactive cursor grid and a dashed "tech text" headline.
- **Slide-out menu** with numbered links and social profiles.
- **Technologies section** with a rotating headline and a looping logo strip.
- **About section** with a halftone image reveal and scroll-reveal text.
- **Experience cards** with spotlight hover effects and falling-text physics.
- **Projects showcase:** an interactive 3D infinite menu, with projects loaded from MongoDB.
- **Multi-step contact form** whose submissions are saved to MongoDB.
- **Dark theme** with a green accent, responsive layout, and a footer with quick links and socials.

## Tech stack

| Layer | Technology |
| --- | --- |
| Front end | React 19, Vite, Tailwind CSS 4, shadcn/ui |
| Animation | GSAP, Motion, Three.js, Matter.js, React Bits components |
| HTTP client | Axios |
| Back end | Node.js, Express 5, CORS |
| Database | MongoDB Atlas (official `mongodb` driver) |
| Config | dotenv (back end), Vite env vars (front end) |
| Hosting | Render |

## Project structure

```
.
├── index.js               # Express API + serves the React build in production
├── package.json           # Back-end dependencies and start script
├── .env.example           # Back-end environment variables
└── Portfolio/             # React front end (Vite)
    ├── .env.example       # Front-end environment variables
    ├── public/            # Images, logos and project thumbnails
    │   └── Portfolio_recreated.projects.json   # Sample project data
    └── src/
        ├── pages/         # Home, Projects
        ├── components/    # React Bits components (InfiniteMenu, LogoLoop, ...)
        ├── ReactBits/     # Menu, cursor grid, contact form
        └── lib/api.js     # Axios instance (reads VITE_API_URL)
```

## API

| Method | Endpoint | Description |
| --- | --- | --- |
| GET | `/api/projects` | Returns all projects |
| GET | `/api/project?id=<number>` | Returns a single project by its numeric `id` |
| POST | `/api/form` | Saves a contact-form submission |

Unknown `/api/*` routes return a JSON 404. When `NODE_ENV=production`, every other route serves the React app from `Portfolio/dist`.

## Environment variables

### Back end (`.env` in the repo root)

| Variable | Description |
| --- | --- |
| `PORT` | Port the server listens on (defaults to `3000`) |
| `DB_URL` | MongoDB connection string (for example a MongoDB Atlas URI) |
| `DB_NAME` | Database name |
| `DB_COLLECTION_P` | Collection that stores projects |
| `DB_COLLECTION_F` | Collection that stores contact-form submissions |
| `NODE_ENV` | Set to `production` to serve the React build from Express |

The server refuses to start if `DB_URL`, `DB_NAME`, `DB_COLLECTION_P` or `DB_COLLECTION_F` is missing.

### Front end (`Portfolio/.env`)

| Variable | Description |
| --- | --- |
| `VITE_API_URL` | Base URL of the API, for example `http://localhost:3000` locally |

> Vite reads `VITE_*` variables at **build time**, so rebuild the front end after changing this value.

## Getting started

### Prerequisites

- Node.js 18 or newer
- A MongoDB database (local, or a free [MongoDB Atlas](https://www.mongodb.com/atlas) cluster)

### 1. Clone and install

```bash
git clone https://github.com/JaspinderSinghMudhar/Portfolio-using-MERN.git
cd Portfolio-using-MERN

# Back end
npm install

# Front end
cd Portfolio
npm install
cd ..
```

### 2. Configure environment variables

```bash
cp .env.example .env
cp Portfolio/.env.example Portfolio/.env
```

Then fill in the values in both files (see the tables above).

### 3. Add some project data

Import the sample data into your projects collection:

```bash
mongoimport --uri "<DB_URL>" --db <DB_NAME> --collection <DB_COLLECTION_P> \
  --jsonArray --file Portfolio/public/Portfolio_recreated.projects.json
```

### 4. Run in development

Use two terminals:

```bash
# Terminal 1: API on http://localhost:3000
npm start

# Terminal 2: React dev server (Vite)
cd Portfolio
npm run dev
```

### 5. Run in production mode locally

```bash
cd Portfolio && npm run build && cd ..
NODE_ENV=production npm start
```

Open http://localhost:3000. Express now serves both the API and the React app.

## Deployment on Render

The live site runs as a single Render **Web Service**, with the Express server also serving the React build.

Example settings:

| Setting | Value |
| --- | --- |
| Build command | `npm install && npm install --include=dev --prefix Portfolio && npm run build --prefix Portfolio` |
| Start command | `npm start` |

Add these in the service's **Environment** tab. Do not commit real values:

- `DB_URL`
- `DB_NAME`
- `DB_COLLECTION_P`
- `DB_COLLECTION_F`
- `NODE_ENV` = `production`
- `VITE_API_URL` = your Render URL (needed at build time)

If you use MongoDB Atlas, allow Render's outbound IPs in Atlas under **Network Access** (or allow access from anywhere for a hobby project).

## Roadmap

- [ ] Dedicated project detail pages
- [ ] Email notification when the contact form is submitted
- [ ] Input validation and rate limiting on `/api/form`
- [ ] Image optimisation for project thumbnails

## Author

**Jaspinder Singh**, Web Developer and UI & UX Designer, based in Dehradun, India.

- Website: https://jaspinder-singh.com/
- GitHub: [@JaspinderSinghMudhar](https://github.com/JaspinderSinghMudhar)

## License

ISC
