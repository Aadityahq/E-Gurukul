# E-gurukul

>A modern e-learning platform (client + server) built with React and Node.js — the repository contains a React front-end in the project root and an Express-based API in the `server/` folder.

## Features

- Course catalog, sections & subsections
- Authentication, profile and course progress tracking
- Payments integration (Razorpay)
- Ratings & reviews, contact form, email notifications
- Image upload via Cloudinary

## Tech stack

- Frontend: React, React Router, Redux Toolkit, Tailwind CSS
- Backend: Node.js, Express, MongoDB
- Payments: Razorpay
- Storage: Cloudinary for images

## Repository layout

- **Root:** project frontend and workspace configuration
  - [package.json](package.json)
  - [tailwind.config.js](tailwind.config.js)
  - [public/index.html](public/index.html)
- **Server:** API and backend code
  - [server/index.js](server/index.js)
  - [server/config/database.js](server/config/database.js)
  - [server/controllers](server/controllers)
  - [server/models](server/models)
  - [server/routes](server/routes)
- **Client source:** React app
  - [src/App.jsx](src/App.jsx)
  - [src/index.js](src/index.js)
  - [src/pages](src/pages)
  - [src/components](src/components)

## Quick start

Prerequisites: Node.js (16+), npm or yarn, and a MongoDB instance (Atlas or local).

Install dependencies (root installs client deps and provides convenience scripts):

```bash
npm install
```

Run both client and server in development:

```bash
npm run dev
```

Notes:
- `npm start` runs the React development server (`react-scripts start`).
- `npm run server` runs the backend: it changes directory into `server` and starts the server script defined there.

If you prefer starting server manually:

```bash
cd server
npm install
npm run dev
```

## Environment variables

Create a `.env` file for the server with at least the following values (names are typical; verify `server/config` files to confirm exact names):

```
MONGO_URI=your_mongodb_uri
JWT_SECRET=your_jwt_secret
CLOUDINARY_CLOUD_NAME=...
CLOUDINARY_API_KEY=...
CLOUDINARY_API_SECRET=...
RAZORPAY_KEY_ID=...
RAZORPAY_KEY_SECRET=...
EMAIL_SERVICE=...
EMAIL_USER=...
EMAIL_PASS=...
```

## Scripts

Key scripts from the root `package.json`:

- `npm start` — start React dev server
- `npm run build` — build the React app for production
- `npm run server` — start backend from `server/`
- `npm run dev` — concurrently run client and server for local development

## Deployment

- Build the frontend: `npm run build` and serve the `build/` output with your preferred static host (Netlify, Vercel, S3+CloudFront, etc.).
- Deploy the Node API separately (Heroku, Railway, Render, DigitalOcean App Platform) and configure environment variables and a production MongoDB.

## Helpful files

- Server README and server-specific notes: [server/README.md](server/README.md)
- Cloudinary config: [server/config/cloudinary.js](server/config/cloudinary.js)
- Database connection: [server/config/database.js](server/config/database.js)

## Contributing

If you'd like to contribute, open an issue or submit a pull request. Follow the existing code style and run linters/formatters before submitting.

## License

This project is provided as-is. Add a license if you intend to open-source (e.g., MIT).

## Contact

If you need help or have questions, see [server/README.md](server/README.md) or open an issue in this repository.
# E-Gurukul Edtech Project
