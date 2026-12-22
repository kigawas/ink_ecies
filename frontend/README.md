# React + TypeScript + Vite

This frontend uses React, TypeScript, Vite, and Biome for linting, formatting, and import
organization.

Currently, two official plugins are available:

- [@vitejs/plugin-react](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react/README.md) uses [Babel](https://babeljs.io/) for Fast Refresh
- [@vitejs/plugin-react-swc](https://github.com/vitejs/vite-plugin-react-swc) uses [SWC](https://swc.rs/) for Fast Refresh

Run `pnpm lint` to check the TypeScript and React source files. Biome configuration lives in
[`biome.jsonc`](./biome.jsonc).
