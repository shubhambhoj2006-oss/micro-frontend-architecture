# Micro Frontend Architecture – React + Vite

A ready-to-run demo showing how a web application can be split into independently developed and deployed frontend applications.

## Architecture

- **Host App** (`host-app`, port `5000`): Main application that loads remote components.
- **Navbar Remote** (`navbar-remote`, port `5001`): Exposes a reusable navigation bar.
- **Products Remote** (`products-remote`, port `5002`): Exposes a product listing module.
- **Module Federation**: `@originjs/vite-plugin-federation` shares React and loads remote modules at runtime.

## Requirements

- Node.js 18 or newer
- npm

## Run the project

Open three separate terminals in the project root.

### Terminal 1 – Navbar remote
```bash
cd navbar-remote
npm install
npm run dev
```

### Terminal 2 – Products remote
```bash
cd products-remote
npm install
npm run dev
```

### Terminal 3 – Host application
```bash
cd host-app
npm install
npm run dev
```

Open **http://localhost:5000** in your browser.

Keep all three development servers running. The host loads the navbar and products modules from the remote apps.

## Project structure

```text
micro-frontend-architecture/
├── host-app/
│   ├── index.html
│   ├── package.json
│   ├── vite.config.js
│   └── src/
│       ├── App.jsx
│       ├── main.jsx
│       └── style.css
├── navbar-remote/
│   ├── index.html
│   ├── package.json
│   ├── vite.config.js
│   └── src/
│       ├── Navbar.jsx
│       └── style.css
└── products-remote/
    ├── index.html
    ├── package.json
    ├── vite.config.js
    └── src/
        ├── ProductList.jsx
        └── style.css
```

## Key concepts demonstrated

1. **Independent modules:** Navbar and product listing are separate applications.
2. **Runtime integration:** The host imports remote components using Module Federation.
3. **Shared dependencies:** React and React DOM are configured as shared libraries.
4. **Independent development:** Each remote has its own package file and Vite server.
5. **Scalability:** Additional remote applications can be added without rewriting the host.

## Technologies

- React
- Vite
- JavaScript
- CSS
- Module Federation (`@originjs/vite-plugin-federation`)

## Note

This is a learning/demo project. For production deployment, configure HTTPS, CORS/security policies, version compatibility, monitoring, and stable remote entry URLs.
