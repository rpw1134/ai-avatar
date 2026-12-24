# AI Avatar

A local, expressive, minimalist geometric SVG AI avatar built incrementally with a decoupled **Brain** (Python / FastAPI) and **Face** (React / TypeScript) communicating over WebSockets.

## Repository Structure

```text
ai-avatar/
├── backend/    # Python + FastAPI ("The Brain") — managed with uv
└── frontend/   # React + TypeScript + Vite ("The Face") — managed with npm
```

## Prerequisites

- **Node.js** & **npm** (for `/frontend`)
- **[uv](https://docs.astral.sh/uv/)** (for `/backend`)

## Quick Start

### Frontend

```bash
cd frontend
npm install
npm run dev
```

### Backend

```bash
cd backend
uv sync
```

See [frontend/README.md](frontend/README.md) and [backend/README.md](backend/README.md) for package-specific details.
