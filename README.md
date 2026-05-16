# Expense Tracer

A simple expense tracking web app. Log spending by category and date, view monthly totals and charts, and keep everything saved in your browser.

## Features

- Add, edit, and delete expenses
- Categories: Food, Transport, Shopping, Bills, Entertainment, Health, Other
- Monthly dashboard with total spent, transaction count, and top category
- Donut chart by category and 6-month spending trend
- Filter expenses by month and category
- Data persists in `localStorage` (no account required)

## Requirements

- [Node.js](https://nodejs.org/) 18 or newer (includes npm)

## Quick start (no install needed)

**Double-click `open-me.html`** in this folder to open the app in Chrome.

> Do **not** open `index.html` directly — that file needs Node.js and will show a blank page.

You need an internet connection the first time (to load React and charts).

## Run with Node.js (optional)

```bash
cd expense-tracer
npm install
npm run dev
```

Open [http://localhost:5173](http://localhost:5173) in your browser.

## Build for production

```bash
npm run build
npm run preview
```

Static files are output to the `dist/` folder. Deploy that folder to Netlify, Vercel, GitHub Pages, or any static host.
