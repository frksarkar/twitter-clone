# Twitter Clone

A full-stack, Twitter/X-inspired social media application with authentication, tweet CRUD, replies, retweets, likes, bookmarks, notifications, follows and real-time messaging.

[![React](https://img.shields.io/badge/React-18-61DAFB?style=flat-square&logo=react&logoColor=black)](https://react.dev)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?style=flat-square&logo=typescript&logoColor=white)](https://www.typescriptlang.org)
[![Vite](https://img.shields.io/badge/Vite-5-646CFF?style=flat-square&logo=vite&logoColor=white)](https://vitejs.dev)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)](https://tailwindcss.com)
[![Node.js](https://img.shields.io/badge/Node.js-Express-339933?style=flat-square&logo=nodedotjs&logoColor=white)](https://nodejs.org)
[![MongoDB](https://img.shields.io/badge/MongoDB-Mongoose-47A248?style=flat-square&logo=mongodb&logoColor=white)](https://www.mongodb.com)
[![Socket.IO](https://img.shields.io/badge/Socket.IO-Realtime-010101?style=flat-square&logo=socketdotio&logoColor=white)](https://socket.io)

## Overview

This project is split into two applications:

- **`client/`** — a single-page React + TypeScript app built with Vite, Zustand and Tailwind CSS.
- **`server/`** — an Express + MongoDB REST API with Socket.IO for real-time messaging, JWT authentication and Firebase Storage for image uploads.

## Features

- **Authentication** — register and login with hashed passwords (`bcrypt`), short-lived JWT access tokens and an `httpOnly` refresh-token cookie. The Axios client automatically refreshes expired access tokens.
- **Tweets** — compose posts with up to four images, view threads, reply, retweet, like, pin and delete posts.
- **Social graph** — follow/unfollow users, view follower and following lists, search users and posts, and edit profile details.
- **Profiles** — profile and cover image uploads (Multer + Firebase Storage), user timelines and follow buttons.
- **Bookmarks** — save and remove bookmarked posts from a dedicated bookmarks page.
- **Notifications** — like, reply and follow notifications with read state.
- **Real-time messaging** — one-to-one chats powered by Socket.IO, including live messages, typing indicators and unread states.
- **Explore & search** — browse and search posts and users from the Explore page.
- **Theme support** — light and dark themes in the client.
- **API documentation** — OpenAPI/Swagger UI served at `/api-docs`.

## Tech Stack

| Layer            | Technologies                                                                 |
| ---------------- | ---------------------------------------------------------------------------- |
| **Frontend**     | React 18, TypeScript, Vite 5, React Router, Tailwind CSS, Zustand, Axios     |
| **UI utilities** | `lucide-react`, `date-fns`, `clsx`, `tailwind-merge`                         |
| **Backend**      | Node.js, Express 4, Mongoose, `express-validator`, `cookie-parser`, `morgan` |
| **Database**     | MongoDB                                                                      |
| **Auth**         | JSON Web Tokens (access + refresh), `bcrypt`                                 |
| **Real-time**    | Socket.IO                                                                    |
| **File uploads** | Multer, Firebase Storage                                                     |
| **Docs & tests** | Swagger (`swagger-jsdoc`, `swagger-ui-express`), Jest                        |

## Project Structure

```text
twitter-clone/
├── client/                     # React + TypeScript frontend (Vite)
│   └── src/
│       ├── api/                # Axios instances and token refresh interceptor
│       ├── components/         # Auth, layout, profile and tweet components
│       ├── contexts/           # Auth context
│       ├── hooks/              # Data fetching, tweet actions and theme hooks
│       ├── layouts/            # Main application layout
│       ├── pages/              # Home, Explore, Notifications, Messages, Bookmarks, Profile, Tweet
│       ├── stores/             # Zustand stores (auth, posts, bookmarks, notifications)
│       ├── types/              # Shared TypeScript types
│       └── utils/              # Class name helpers
└── server/                     # Express + Socket.IO backend
    ├── app/                    # Express app and middleware wiring
    ├── config/                 # Database, Firebase, token and Socket.IO configuration
    ├── controller/             # Route controllers
    ├── middleware/             # Auth, validation, error handling
    ├── model/                  # Mongoose schemas
    ├── routers/                # REST routers and Swagger setup
    ├── util/                   # Token and upload helpers
    ├── views/                  # Legacy server-rendered Pug views
    ├── test/                   # Jest tests
    └── server.js               # HTTP + Socket.IO entry point
```

## Getting Started

### Prerequisites

- Node.js 18 or newer
- MongoDB running locally or a MongoDB Atlas connection string
- A Firebase project with **Storage** enabled (for image uploads)

### 1. Clone the repository

```bash
git clone https://github.com/frksarkar/twitter-clone.git
cd twitter-clone
```

### 2. Set up the server

```bash
cd server
npm install
```

Create `server/.env`:

```env
PORT=3000

# Database
MONGODB_URL=mongodb://127.0.0.1:27017/twitter-clone

# JWT
JWT_SECRET=your_access_token_secret
JWT_EXPIRATION=15m
REFRESH_TOKEN_EXPIRATION=7d
REFRESH_TOKEN_SECRET=your_refresh_token_secret

# Firebase (Web SDK config + Storage bucket)
API_KEY=your_firebase_api_key
AUTH_DOMAIN=your-project.firebaseapp.com
DATABASE_URL=https://your-project-default-rtdb.firebaseio.com
PROJECT_ID=your-project-id
STORAGE_BUCKET=your-project.appspot.com
MESSAGING_SENDER_ID=your_sender_id
APP_ID=your_app_id
FIREBASE_STORAGE_BUCKET=your-project.appspot.com
```

Start the API server:

```bash
npm run dev:start     # nodemon (development)
# or
npm run pro:start     # node server.js (production)
```

The server listens on `http://localhost:3000`. Swagger UI is available at [http://localhost:3000/api-docs](http://localhost:3000/api-docs).

### 3. Set up the client

```bash
cd ../client
npm install
```

Create `client/.env`:

```env
VITE_API_BASE_URL=http://localhost:3000
```

Start the Vite dev server:

```bash
npm run dev
```

Open [http://localhost:5173](http://localhost:5173). The server's CORS policy is configured for this origin.

## Available Scripts

### Server (`server/`)

| Command               | Description                              |
| --------------------- | ---------------------------------------- |
| `npm run dev:start`   | Start the API with nodemon              |
| `npm run pro:start`   | Start the API with Node                  |
| `npm test`            | Run the Jest test suite                  |

### Client (`client/`)

| Command           | Description                         |
| ----------------- | ----------------------------------- |
| `npm run dev`     | Start the Vite development server   |
| `npm run build`   | Build the production bundle         |
| `npm run preview` | Preview the production build        |
| `npm run lint`    | Run ESLint                          |

## API Overview

All protected endpoints expect an `Authorization: Bearer <accessToken>` header.

| Group            | Base path            | Highlights                                                                 |
| ---------------- | -------------------- | -------------------------------------------------------------------------- |
| **Auth**         | `/login`, `/register`, `/logout`, `/api/refresh-token` | Cookie-based refresh flow and access-token renewal |
| **Posts**        | `/api/posts`         | Create (with up to 4 images), read, delete, like, retweet, pin             |
| **Replies**      | `/api/replies`       | Fetch replies for a post, create a reply (with images), delete a reply     |
| **Bookmarks**    | `/api/bookmarks`     | List bookmarks and toggle a bookmark                                       |
| **Chats**        | `/api/chats`         | List, create, read and update chats                                        |
| **Messages**     | `/api/messages/:chatId` | Fetch and send messages inside a chat                                   |
| **Users**        | `/users`             | Search users, follow/unfollow, view followers, update profile and images   |
| **Notifications**| `/notifications`     | List and mark notifications as read                                        |
| **Search**       | `/search`            | Search posts and users                                                     |

Interactive documentation for every endpoint is available in Swagger UI at `/api-docs`.

## Real-Time Events

The Socket.IO server (`server/config/socket.js`) handles:

- `setup` — join a user-specific room
- `join-chats` — join a chat room
- `typing` — broadcast typing state to a chat room
- `message` / `receive-message` — deliver new messages in real time

## Notes

- Make sure MongoDB is reachable before starting the server; the server connects to MongoDB and Firebase Storage on boot.
- Image uploads require valid Firebase Storage credentials in `server/.env`.
- The client's API base URL is configurable through `VITE_API_BASE_URL` (see `client/.env`).
- CORS on the server currently allows `http://localhost:5173` with credentials — update it in `server/app/app.js` if you run the client on a different origin.

## Author

**Omar Faruk Sarkar** — Full-Stack Engineer

- GitHub: [@frksarkar](https://github.com/frksarkar)
- Portfolio: [frksarkar.com](https://www.frksarkar.com)
- LinkedIn: [frk-sarkar](https://www.linkedin.com/in/frk-sarkar/)
- Email: [frksarkar1@gmail.com](mailto:frksarkar1@gmail.com)
