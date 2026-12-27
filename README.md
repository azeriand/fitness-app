# Fitness App

A React single-page application for fitness planning and workout management.

**[Live demo](https://fitness.andrearc.com)** · **[Source code](https://github.com/azeriand/fitness-app)**

Fitness App is a frontend project built with React and Vite. It brings together multiple routed views, reusable UI components, shared application contexts, and browser-side persistence for an interactive fitness experience.

## Features

- Seven routed views.
- Reusable in-house UI components.
- Shared application state managed with React Context.
- Persistent client-side data using `localStorage` to support the demo without a backend.
- Native HTML5 drag-and-drop interactions.
- A reusable drag-and-drop hook for immutable item reordering in two feature views.
- Responsive interface using Tailwind CSS and Material UI.
- Charts and date-related UI components.

## Tech stack

| Area | Technologies |
|---|---|
| UI | React 18, JavaScript |
| Build tooling | Vite 6 |
| Routing | React Router 7 |
| Styling | Tailwind CSS 4, Sass |
| Components | Material UI 6, Azeriand Library |
| State | React Context API |
| Browser APIs | HTML5 Drag and Drop, localStorage |
| Charts | Chart.js, react-chartjs-2 |
| Date handling | Day.js, MUI X Date Pickers |
| Quality | ESLint |

## Demo

Try the deployed application: **[fitness.andrearc.com](https://fitness.andrearc.com)**.

The demo uses browser storage to persist application data locally. It does not rely on a production backend.

## Local development

### Requirements
- Node.js `20.10.0` (see `.nvmrc`).
- Yarn (the repository includes `yarn.lock` and configures the `node-modules` linker).

### Install dependencies

```bash
yarn install
```

### Start the development server

```bash
yarn dev
```

Vite prints the local development URL in the terminal (by default, [http://localhost:5173](http://localhost:5173)).

## Available scripts

```bash
yarn dev       # Start the Vite development server
yarn build     # Create a production build
yarn preview   # Preview the production build locally
yarn lint      # Run ESLint
```

## Implementation notes

The application uses context providers to share state across its feature areas. The root component composes popup, theme, training, and settings contexts around the main application content.

The project also includes a reusable drag-and-drop hook built on the native HTML5 API. It supports immutable item reordering and is used in more than one feature view.

## Project status

A frontend portfolio project focused on React application structure, reusable components, shared state, browser persistence, and interactive UI behavior.
