# Cine Seek - A Progressive Web App (PWA) Movie App

Cine Seek is a movie application built with Next.js and styled as a Progressive Web App (PWA). This project demonstrates how to add PWA capabilities to a Next.js application, including an offline-first strategy, a web app manifest, and a service worker for caching.

# Features
Progressive Web App (PWA): Install the app on your home screen and use it with a native app-like experience.

Offline Functionality: Access cached content even without an internet connection.

Responsive Design: Optimized for a seamless experience on both desktop and mobile devices.

Next.js: Server-side rendering (SSR) and static site generation (SSG) for fast performance.

Getting Started
Prerequisites
Node.js (LTS version)

npm

Installation
Clone the repository:

Bash

git clone https://github.com/YOUR_USER_NAME/alx-pwa-0x01.git
cd alx-movie-app
Install dependencies:

Bash

npm install
Project Structure
This project follows a standard Next.js directory structure with a few key additions for PWA functionality.

next.config.ts: Configures the next-pwa package to generate a service worker.

public/manifest.json: Defines the PWA's metadata, including app name, icons, and display settings.

public/icons/: Contains the various icon sizes required by the web app manifest.

pages/_document.tsx: Links the manifest.json file to the application's HTML head.

PWA Configuration
next.config.ts
The next-pwa package is integrated into the Next.js configuration to automate service worker generation.

JavaScript

// next.config.ts
import withPWAInit from "@ducanh2912/next-pwa";
import type { NextConfig } from "next";

const withPWA = withPWAInit({
  dest: 'public'
});

const nextConfig: NextConfig = {
  reactStrictMode: true,
  images: {
    domains: ['m.media-amazon.com'],
  },
};

export default withPWA(nextConfig);
public/manifest.json
This file provides crucial information to the browser for installing the PWA.

JSON

// public/manifest.json
{
  "name": "Cine Seek",
  "short_name": "CineSeek",
  "icons": [
    {
      "src": "/icons/android-chrome-192x192.png",
      "sizes": "192x192",
      "type": "image/png",
      "purpose": "any maskable"
    },
    {
      "src": "/icons/apple-icon-152x152.png",
      "sizes": "152x152",
      "type": "image/png"
    },
    {
      "src": "/icons/ms-icon-310x310.png",
      "sizes": "310x310",
      "type": "image/png"
    }
  ],
  "theme_color": "#FFFFFF",
  "background_color": "#FFFFFF",
  "start_url": "/",
  "display": "standalone",
  "orientation": "portrait"
}
How to Run
Development Mode
To run the application in development mode with hot-reloading:

Bash

npm run dev
The app will be available at http://localhost:3000.

Production Build
To build the application for production:

Bash

npm run build
To start the production server:

Bash

npm run start