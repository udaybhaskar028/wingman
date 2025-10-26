# WingMan — Day 1 Tutorial (Windows 11)

## What you built today
- Express backend at http://localhost:4000/ with `/api` health route
- Vite + React frontend at http://localhost:5173/
- TailwindCSS active (indigo heading + red square)
- Dev proxy: React `/api` → backend 4000

## Key files
wingman/
├─ server/
│  ├─ .env                 # PORT=4000 (Day 2: add MONGO_URI)
│  └─ src/
│     ├─ index.js          # express app + routes + app.listen
│     └─ config/db.js      # Mongo connect (wired Day 2)
├─ client/
│  ├─ index.html           # root div + /src/main.jsx
│  └─ src/
│     ├─ main.jsx          # imports index.css, mounts <App/>
│     ├─ App.jsx           # Tailwind sanity view
│     └─ index.css         # @tailwind base; components; utilities;
└─ README.md

## Troubleshooting notes (Windows)
- **PowerShell scripts disabled**  
  Use CMD or run:  
  Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned

- **.env write permission / wrong directory**  
  Keep `.env` in `server/` (not in `src/`).  
  If blocked, create via:  
  echo PORT=4000 > .env

- **Nodemon clean exit / localhost not connecting**  
  Missing app.listen(...) in server/src/index.js

- **Tailwind PostCSS plugin moved**  
  Install @tailwindcss/postcss and update config:  
  export default { plugins: { '@tailwindcss/postcss': {}, autoprefixer: {} } }

## Next (Day 2)
- Add Mongoose models: Job, Application
- Build REST endpoints for Jobs & Applications
- Test with Postman
