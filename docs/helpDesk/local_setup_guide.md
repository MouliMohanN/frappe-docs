# Frappe Helpdesk Local Development Setup Guide

This document outlines the step-by-step commands used to set up Frappe Helpdesk locally on an existing Frappe Bench environment, including troubleshooting steps.

## Prerequisites
- A working Frappe Bench installation.
- Python, Node.js, Yarn, MariaDB/PostgreSQL, and Redis.

## Setup Steps

All backend commands must be run from the root of your bench directory (e.g., `~/frappe/my-bench`).

### 1. Start the Bench Server
Start all required background services (web server, workers, Redis, Socket.io):
```bash
bench start
```
*Note: Keep this running in its own terminal tab.*

### 2. Create a New Site
In a new terminal tab (inside the bench directory), create the isolated database for Helpdesk:
```bash
bench new-site helpdesk.test
```

### 3. Map the Site Locally
Add an entry to `/etc/hosts` to route `http://helpdesk.test` to your local machine:
```bash
bench --site helpdesk.test add-to-hosts
```
*Requires administrator privileges.*

### 4. Download Required Applications
Fetch the Helpdesk application and its dependency (Telephony) from GitHub:
```bash
bench get-app https://github.com/frappe/telephony
bench get-app https://github.com/frappe/helpdesk
```

### 5. Install the Apps on the Site
Run the database migrations to install the specific schema (DocTypes) for Helpdesk on your new site:
```bash
bench --site helpdesk.test install-app helpdesk
```

### 6. Enable Developer Mode (Crucial for Frontend Development)
If you are running the Vite front-end development server, you **must** enable developer mode on your site. Without this, the frontend will encounter a `500 Internal Server Error` and `frappe.exceptions.ValidationError` when trying to fetch the development context.

```bash
bench --site helpdesk.test set-config developer_mode 1
```
*This updates `site_config.json`.*

### 7. Start the Frontend Development Server (Vite)
Navigate to the Helpdesk Vue app directory, install Node modules, and start Vite:
```bash
cd apps/helpdesk/desk
yarn install
yarn dev --host helpdesk.test
```

## Accessing the Application
Once both `bench start` and `yarn dev` are running, and Developer Mode is enabled, you can access the application in your browser at:
`http://helpdesk.test:8080` (or whichever port Vite assigned).

Login with the default credentials:
- **Username:** Administrator
- **Password:** admin
