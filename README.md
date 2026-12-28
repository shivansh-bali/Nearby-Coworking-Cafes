# Nearby Coworking Cafes

Nearby Coworking Cafes is a full-stack web application designed to help users discover work-friendly cafes, explore places around them, share reviews and connect with other people. It also provides cafe owners with tools to register and manage their businesses through a dedicated dashboard.

## Features

- **Cafe Discovery:** Browse cafes, explore locations on interactive maps, and view cafe details, amenities, photos and reviews.
- **User Management:** Registration, login, social authentication, profile management and saved cafes.
- **Reviews & Recommendations:** Share cafe experiences, review places and discover recommended cafes.
- **Social Networking:** Discover people, manage invitations, chat and receive notifications.
- **Cafe Management:** Cafe registration, verification, business profiles and a dedicated owner dashboard.
- **Admin Dashboard:** Manage users, cafes, reviews, blog content, inquiries and recommendations.

## Tech Stack

| Component | Technologies |
|---|---|
| Frontend | React.js, TypeScript, SCSS |
| UI | Material UI, Mantine, Bootstrap |
| State Management | Redux Toolkit |
| Backend | Node.js, Express.js |
| Database | MongoDB, Mongoose |
| Authentication | JWT, Firebase Authentication |
| Maps & Location | Mapbox, Geolocation API |
| Cloud Services | AWS, Firebase |
| Deployment | Docker, AWS S3, CloudFront |
| CI/CD | GitHub Actions |

## Project Structure

```text
Nearby-Coworking-Cafes/
├── React/              # Frontend application
│   ├── src/
│   ├── public/
│   └── package.json
│
├── Backend-Node/       # Backend application
│   ├── config/
│   ├── src/
│   │   ├── controllers/
│   │   ├── middleware/
│   │   ├── models/
│   │   ├── routes/
│   │   └── utils/
│   └── package.json
│
└── README.md
```

## Getting Started

**Prerequisites:** Node.js, npm and MongoDB.

### 1. Clone the repository

```bash
git clone https://github.com/shivansh-bali/Nearby-Coworking-Cafes.git
cd Nearby-Coworking-Cafes
```

### 2. Start the backend

```bash
cd Backend-Node
npm install
npm run dev
```

Configure the required environment variables in `config/config.env` before starting the server.

### 3. Start the frontend

Open another terminal:

```bash
cd React
npm install --legacy-peer-deps
npm start
```

The frontend runs at `http://localhost:3000`.

Ensure that the frontend API configuration points to your running backend and that the required Firebase and Mapbox credentials are configured.

## Deployment

The project includes Docker-based backend deployment configuration and GitHub Actions workflows for frontend CI/CD.

The frontend build is deployed to AWS S3, with CloudFront cache invalidation configured for production deployments. The backend deployment documentation covers running the application on AWS EC2.
