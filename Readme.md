# VideoTube Backend

A RESTful backend API for a video-sharing platform built with Node.js, Express, and MongoDB.

- Data Model: [Eraser Diagram](https://app.eraser.io/workspace/YtPqZ1VogxGy1jzIDkzj?origin=share)

---

## Features

- User registration with avatar and optional cover image uploads (Multer + Cloudinary)
- JWT authentication with `httpOnly` access and refresh token cookies
- Password hashing and verification using `bcrypt`
- Protected routes with `verifyJWT` middleware
- Account management (profile details, password, avatar, cover image)
- Channel profile and watch history via MongoDB aggregation pipelines
- Mongoose models for `User`, `Video`, `Subscription`, `Comment`, `Like`, `Tweet`, and `Playlist`
- Standardized `apiResponse`, `apiError`, and `asyncHandler` utilities

---

## Tech Stack

| Layer      | Technology                      |
| :--------- | :------------------------------ |
| Runtime    | Node.js (ES Modules)            |
| Framework  | Express                         |
| Database   | MongoDB Atlas, Mongoose         |
| Auth       | JSON Web Tokens, bcrypt         |
| Uploads    | Multer, Cloudinary              |
| Tooling    | Nodemon, Prettier, dotenv       |

---

## Project Structure

```text
src/
├── constants.js
├── app.js
├── index.js
├── db/
│   └── index.js
├── controllers/
│   └── user.controller.js
├── middlewares/
│   ├── auth.middleware.js
│   └── multer.middleware.js
├── models/
│   ├── comment.model.js
│   ├── like.model.js
│   ├── playlist.model.js
│   ├── subscription.model.js
│   ├── tweet.model.js
│   ├── user.model.js
│   └── video.model.js
├── routes/
│   └── user.routes.js
└── utils/
    ├── apiError.js
    ├── apiResponse.js
    ├── asyncHandler.js
    └── cloudinary.js
```

---

## Getting Started

### 1. Install dependencies

```bash
npm install
```

### 2. Configure environment variables

Create a `.env` file in the project root:

```env
PORT=8000
MONGODB_URL=mongodb+srv://<username>:<password>@<cluster>.mongodb.net
CORS_ORIGIN=*

ACCESS_TOKEN_SECRET=your_access_token_secret
ACCESS_TOKEN_EXPIRY=1d
REFRESH_TOKEN_SECRET=your_refresh_token_secret
REFRESH_TOKEN_EXPIRY=10d

CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret
```

Notes:
- Allow your IP in MongoDB Atlas under Security -> Network Access.
- Keep `.env` out of version control.

### 3. Run the development server

```bash
npm run dev
```

---

## API Endpoints

Base URL: `/api/v1/users`

| Method  | Endpoint           | Auth      | Description                                                               |
| :------ | :----------------- | :-------- | :------------------------------------------------------------------------ |
| `POST`  | `/register`        | Public    | Register a user (`multipart/form-data`: `avatar` required, `coverImage` optional) |
| `POST`  | `/login`           | Public    | Log in and issue access and refresh tokens                                |
| `POST`  | `/refresh-token`   | Public    | Rotate access and refresh tokens                                          |
| `POST`  | `/logout`          | Protected | Clear refresh token and auth cookies                                      |
| `POST`  | `/change-password` | Protected | Update the current user's password                                        |
| `GET`   | `/current-user`    | Protected | Fetch the authenticated user's profile                                    |
| `PATCH` | `/update-account`  | Protected | Update `fullname` and `email`                                             |
| `PATCH` | `/avatar`          | Protected | Update user avatar (`multipart/form-data`)                                |
| `PATCH` | `/cover-image`     | Protected | Update user cover image (`multipart/form-data`)                           |
| `GET`   | `/c/:username`     | Protected | Fetch channel profile with subscriber counts                              |
| `GET`   | `/history`         | Protected | Fetch the authenticated user's watch history                              |

---

## Roadmap

- Controllers and routes for videos, comments, likes, tweets, subscriptions, and playlists
- Global JSON error-handling middleware
- Request validation and pagination support
