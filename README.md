# TooDoo — Svelte To-Do App

A small task manager built with SvelteKit. It supports adding, completing, deleting, filtering, and clearing completed tasks. Tasks are saved in the browser with localStorage.

## Run locally

1. Install Node.js (LTS).
2. Open this folder in Visual Studio Code.
3. Open Terminal → New Terminal.
4. Run `npm install`.
5. Run `npm run dev -- --open`.

## Build

Run `npm run build` to check the production build.

## Deploy to Netlify

1. Push this project to a GitHub repository.
2. In Netlify, choose **Add new site → Import an existing project**.
3. Connect GitHub and select this repository.
4. Set the build command to `npm run build`.
5. For a SvelteKit deployment, install/configure the Netlify adapter if Netlify does not detect it automatically. See https://svelte.dev/docs/kit/adapter-netlify.

## Extra functionality

- Task progress percentage and progress bar
- All / Active / Done filters
- Clear completed tasks
- Persistent tasks using localStorage
- Responsive layout and keyboard-friendly controls
