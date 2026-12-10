# HarnessTest

A basic React application (Create React App tooling via `react-scripts`) with a top navigation bar and three blank pages.

## Routes

| Page     | Route      |
| -------- | ---------- |
| Home     | `/`        |
| About Us | `/about`   |
| Contact  | `/contact` |

## Getting started

Requires Node.js 18+ and npm.

```bash
npm install
npm start      # dev server at http://localhost:3000
npm run build  # production build in ./build
npm test       # run tests
```

## Project structure

```
public/index.html          HTML template
src/index.js               Entry point (BrowserRouter)
src/App.js                 Route definitions
src/components/NavBar.js   Top navigation bar
src/pages/                 Home, About, Contact (blank for now)
```
