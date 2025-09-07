# Electron

A modern Electron desktop application built with React, TypeScript, and Vite.

## Tech Stack

- **Electron** - Desktop application framework
- **React 19** - UI framework
- **TypeScript** - Type safety
- **Vite** - Fast build tool and dev server
- **ESLint** - Code linting

## Prerequisites

- Node.js (version 18 or higher)
- npm (comes with Node.js)

## Installation

1. Clone the repository:
   ```bash
   git clone <repository-url>
   cd lmn8-electron
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

## Development

To start the application in development mode:

```bash
npm run dev
```

This command runs both the React development server and Electron in parallel with hot reloading.

### Individual Development Commands

- Start React dev server only: `npm run dev:react`
- Start Electron only: `npm run dev:electron`
- Transpile Electron TypeScript: `npm run transpile:electron`

## Building

Build the application for production:

```bash
npm run build
```

This compiles TypeScript and builds the React application using Vite.

## Distribution

Create distributable packages for different platforms:

### macOS (ARM64)
```bash
npm run dist:mac
```

### Windows (x64)
```bash
npm run dist:win
```

### Linux (x64)
```bash
npm run dist:linux
```

## Code Quality

Run ESLint to check code quality:

```bash
npm run lint
```

Preview the built application:

```bash
npm run preview
```

## Project Structure

- `src/` - Source code
  - `electron/` - Electron main process code
  - React components and application code
- `dist-electron/` - Compiled Electron code
- `dist/` - Built React application

## Scripts Reference

| Script | Description |
|--------|-------------|
| `npm run dev` | Start development mode (React + Electron) |
| `npm run build` | Build for production |
| `npm run lint` | Run ESLint |
| `npm run preview` | Preview built application |
| `npm run dist:mac` | Create macOS distribution |
| `npm run dist:win` | Create Windows distribution |
| `npm run dist:linux` | Create Linux distribution |