# test_vue2

This is a Vue 2 project with PWA (Progressive Web App) support.

## Build Setup

``` bash
# Scripts
- `npm run dev` — Start development server
- `npm run build` — Build for production
- `npm run build:pwa` — Build for production (PWA)

# PWA Features
- Service worker registered at `public/service-worker.js`
- Manifest at `public/manifest.json`

# How to use
1. Run `npm install` to install dependencies.
2. Run `npm run dev` to start the development server.
3. Build for production with `npm run build:pwa`.

# Notes
- Make sure to replace the logo in `static/logo.png` for your own app icon.
- The service worker and manifest are basic and can be extended for advanced PWA features.
# install dependencies
npm install

# serve with hot reload at localhost:8080
npm run dev

# build for production with minification
npm run build

# build for production and view the bundle analyzer report
npm run build --report
```

For a detailed explanation on how things work, check out the [guide](http://vuejs-templates.github.io/webpack/) and [docs for vue-loader](http://vuejs.github.io/vue-loader).
