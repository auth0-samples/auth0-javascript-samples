# Auth0 JavaScript Sample

A minimal single-page application demonstrating Auth0 login, logout, and user profile using the [Auth0 SPA SDK](https://github.com/auth0/auth0-spa-js).

## Requirements

- Node.js 20+
- An [Auth0](https://auth0.com) account with an application configured for this sample

## Setup

This sample is configured for the Auth0 SPA application in `index.html`. In the Auth0 dashboard, set:

- **Allowed Callback URLs:** `http://localhost:3000/`
- **Allowed Logout URLs:** `http://localhost:3000/`
- **Allowed Web Origins:** `http://localhost:3000`

Install dependencies:

```bash
npm install
```

To use a different Auth0 application, configure the sample with its domain and client ID:

```bash
npm run auth0-config -- --domain YOUR_DOMAIN --clientId YOUR_CLIENT_ID --port 3000
```

This writes the public SPA configuration into `index.html` and saves the port to `.auth0.config.json`.

## Run

```bash
npm run dev
```

The app starts at `http://localhost:3000`.

## Try it out

1. Click **Signup** to create a new user in your Auth0 tenant.
2. Complete the signup flow on the Auth0 Universal Login page.
3. Once redirected back, view the newly created user's details in the **User Profile** section.
