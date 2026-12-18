# SRM Full Stack Challenge: Graph Hierarchy Builder

A small full-stack app that takes a list of parent to child relationships (for example `A->B`), validates them, and builds the resulting hierarchy. It reports invalid entries, duplicate edges and cycles.

## Stack

- **Backend:** Node.js, Express, CORS, body-parser (`backend/index.js`, `POST /bfhl`)
- **Frontend:** a single-page HTML/CSS/JS client (`frontend/index.html`)

## How it works

1. The client sends a JSON body `{ "data": ["A->B", "A->C", ...] }` to `/bfhl`.
2. Each entry is validated: it must be a single uppercase node pair in the form `X->Y`, and self-loops are rejected.
3. Duplicate edges are collected separately, and each child keeps one parent.
4. The response lists the valid hierarchy, invalid entries, duplicate edges and a summary.

## Run it locally

```bash
# Backend (port 3000 by default; set PORT to change it)
cd backend
npm install
node index.js

# Frontend: open frontend/index.html in a browser while the backend is running
```

## Project layout

```
backend/    Express API
frontend/   Static client
```
