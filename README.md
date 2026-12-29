# Memoir — React Notes Management Application

A responsive notes manager built with React.js and Vite.

## Features
- Create, display, edit, and delete notes.
- Search notes by title or content.
- Pin important notes and choose note colors.
- Grid and list views; sort by recent update or title.
- React Router navigation using HashRouter for GitHub Pages compatibility.
- Reusable React components and Hooks (`useState`, `useEffect`, `useMemo`).
- Automatically persists notes using browser Local Storage.
- Responsive desktop and mobile interface.

## Run locally
1. Install Node.js LTS.
2. Open this folder in a terminal.
3. Run `npm install`.
4. Run `npm run dev`.
5. Open the local URL printed by Vite.

## Deploy to GitHub Pages
This project includes `.github/workflows/deploy.yml`. Upload the entire project structure to the `main` branch. In repository Settings > Pages, set the source to **GitHub Actions**. The workflow installs dependencies, builds the Vite app, and deploys the `dist` folder after each push.

## Local Storage
Notes are saved in the current browser's Local Storage. They remain after refreshing that browser, but are not synced across browsers or devices.
