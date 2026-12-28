# Sky Force Advanced

A browser-based 3D flight simulator built with Three.js and Vite.

## Run locally

```bash
npm install
npm run dev
```

## Production build

```bash
npm run build
npm run preview
```

## Deploy to Vercel

Import this repository into Vercel. Set the **Root Directory** to the folder containing `package.json` and `index.html` (the repository root for this archive). Use:

- Framework preset: Vite
- Install command: `npm install`
- Build command: `npm run build`
- Output directory: `dist`

The entry script uses a relative path (`./src/main.js`) and Vite `base: './'` so it also works when deployed under a project subpath.

Requires a modern browser with WebGL 2. WebGPU is not the active renderer in this build.
