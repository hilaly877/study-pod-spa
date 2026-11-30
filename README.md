# Campus Study Pods — SPA Demo (`study-pod-spa`)

A static Single Page Application (SPA) demonstration built with **React**, **TypeScript**, **Vite**, and **Bootstrap 5**. It showcases a campus study pod directory with client-side tab navigation, category filtering, and a detail inspection modal without full page reloads.

## Features

- **SPA Tab Navigation** (`Navbar`): Switch seamlessly between **Pods Directory** and **SPA Guide** without reloading `index.html`.
- **Category Filtering** (`App`): Filter the directory by **All Pods**, **Solo Pods**, or **Group Pods**.
- **Responsive Pod Cards** (`PodCard`): Displays each pod's ID, status badge (`Available`, `Occupied`, `Maintenance`), name, floor, category, seat capacity, and included equipment in a responsive Bootstrap grid.
- **Detail Modal** (`PodDetailModal`): Click **View Details** on any pod card to inspect its location, category, capacity, current status, and equipment list in a modal dialog.
- **Type-Safe Data Model** (`StudyPod`): Uses TypeScript types (`PodCategory`, `PodStatus`, `StudyPod`) to enforce the structure of pod data at compile time.

## Tech Stack

- **UI Framework:** React 19 (`react`, `react-dom`)
- **Language:** TypeScript
- **Build Tool:** Vite (`@vitejs/plugin-react`, `@vitejs/devtools`)
- **Styling:** Bootstrap 5.3.3 (loaded via CDN in `index.html`)
- **Linter:** Oxlint (`.oxlintrc.json`)

## Project Structure

```text
study-pod-spa/
├── index.html                   # Entry HTML with Bootstrap 5.3.3 CDN links
├── package.json                 # Dependencies and npm scripts
├── vite.config.ts               # Vite configuration
├── .oxlintrc.json               # Oxlint rules configuration
├── public/
│   └── favicon.svg
└── src/
    ├── main.tsx                 # React root mount
    ├── index.css                # Base stylesheet
    ├── App.tsx                  # Main SPA state (active tab, filter, selected pod)
    ├── types/
    │   └── pod.ts               # PodCategory, PodStatus, and StudyPod types
    ├── data/
    │   └── pods.ts              # Static STUDY_PODS dataset (POD-101 to POD-202)
    └── components/
        ├── Navbar.tsx           # Top navigation bar with tab switcher
        ├── PodCard.tsx          # Individual study pod summary card
        └── PodDetailModal.tsx   # Modal displaying full pod details
```

## Getting Started

### Prerequisites

- Node.js and npm installed on your machine.

### Installation

```bash
npm install
```

### Available Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the Vite development server with HMR |
| `npm run build` | Type-check with `tsc -b` and build for production with Vite |
| `npm run lint` | Run Oxlint across the codebase |
| `npm run preview` | Preview the production build locally |
