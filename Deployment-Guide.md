# Deployment Guide

This project can be run in both development and production environments.

## Development Mode

Frontend development server:

```bash
cd frontend/
npm install
npm run dev
```

Backend server:

```bash
cd backend/
npm install
node server.js
```

## Production Build (Frontend)

To create an optimized frontend build:

```bash
cd frontend/
npm run build
```

This command generates a `dist/` folder containing static files.

## Deployment Using Apache

The generated build files can be deployed using the Apache web server.

Example:

`sudo cp -r dist/* /var/www/html/`

Restart Apache:

`sudo systemctl restart apache2`

After deployment, the application can be accessed through the browser.