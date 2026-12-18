# My Portfolio — macOS-inspired desktop

An interactive portfolio presented as a browser-based desktop, with a dock, top bar and window manager.

## Features

- Desktop shortcuts for resume preview and projects.
- Open, close, minimize, maximize and focus application windows.
- Light/dark theme switching.

## Stack

React 19, Vite 7, Tailwind CSS 4, GSAP, Framer Motion and Lucide React.

## Run locally

```bash
npm install
npm run dev
```

Use `npm run build` for production, `npm run preview` to preview the build and `npm run lint` for ESLint.

## Structure

- `src/App.jsx`: desktop composition and theme state.
- `src/components/macOS/`: desktop interface components.
- `src/hooks/useWindowManager.jsx`: window state management.
- `public/`: static assets.

## Original Vite template notes

# React + Vite

This template provides a minimal setup to get React working in Vite with HMR and some ESLint rules.

Currently, two official plugins are available:

- [@vitejs/plugin-react](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react) uses [Babel](https://babeljs.io/) (or [oxc](https://oxc.rs) when used in [rolldown-vite](https://vite.dev/guide/rolldown)) for Fast Refresh
- [@vitejs/plugin-react-swc](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react-swc) uses [SWC](https://swc.rs/) for Fast Refresh

## React Compiler

The React Compiler is not enabled on this template because of its impact on dev & build performances. To add it, see [this documentation](https://react.dev/learn/react-compiler/installation).

## Expanding the ESLint configuration

If you are developing a production application, we recommend using TypeScript with type-aware lint rules enabled. Check out the [TS template](https://github.com/vitejs/vite/tree/main/packages/create-vite/template-react-ts) for information on how to integrate TypeScript and [`typescript-eslint`](https://typescript-eslint.io) in your project.
