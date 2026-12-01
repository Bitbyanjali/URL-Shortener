# 🔗 URL Shortener

A server-rendered URL Shortener application built with **Node.js, Express.js, MongoDB, Mongoose, and EJS**.

The application allows registered users to create short links, redirect visitors to their original URLs, and track link visits.

## ✨ Features

- **User Registration:** Create an account with a name, email, and password.
- **User Login:** Authenticate users and generate a JWT.
- **URL Shortening:** Generate a unique short ID for an original URL.
- **URL Redirection:** Redirect visitors from a short URL to its original destination.
- **Visit Tracking:** Record timestamps when a short URL is accessed.
- **Link Analytics:** Retrieve total clicks and visit-history timestamps.
- **User-specific Links:** Associate shortened URLs with the user who created them.
- **Server-rendered Interface:** Render home, signup, and login pages using EJS.

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| Node.js | JavaScript runtime |
| Express.js | Server and routing |
| MongoDB | Database |
| Mongoose | MongoDB object modelling |
| EJS | Server-side templates |
| JSON Web Token (JWT) | Token generation and verification |
| Cookie Parser | Cookie parsing |
| ShortID | Short ID generation |
| Nodemon | Development server restarting |

## 📁 Project Structure

```text
URL-Shortener/
│
├── controllers/
│   ├── url.js
│   └── user.js
│
├── middlewares/
│   └── auth.js
│
├── models/
│   ├── url.js
│   └── user.js
│
├── routes/
│   ├── staticRouter.js
│   ├── url.js
│   └── user.js
│
├── service/
│   └── auth.js
│
├── views/
│   ├── home.ejs
│   ├── login.ejs
│   └── signup.ejs
│
├── connect.js
├── index.js
├── package.json
├── package-lock.json
└── .gitignore
```

## ⚙️ Prerequisites

Before running the project, install:

- [Node.js](https://nodejs.org/)
- npm (included with Node.js)
- [MongoDB Community Server](https://www.mongodb.com/try/download/community)

The current application configuration connects to a local MongoDB database named `short-url`.

## 🚀 Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/Bitbyanjali/URL-Shortener.git
```

### 2. Navigate to the project directory

```bash
cd URL-Shortener
```

### 3. Install dependencies

```bash
npm install
```

### 4. Start MongoDB

Make sure your local MongoDB server is running.

The current source code uses:

```text
mongodb://localhost:27017/short-url
```

### 5. Start the application

```bash
npm start
```

The application is configured to run on:

```text
http://localhost:8001
```

**Note:** The current repository has configuration and middleware issues that need to be corrected before the application can run end-to-end. See Known Limitations below.

## 🔌 Routes and Functionality

The following routes are defined in the current source code.

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/` | Home page |
| GET | `/signup` | Signup page |
| GET | `/login` | Login page |
| POST | `/user` | Register a user |
| POST | `/user/login` | Authenticate a user |
| POST | `/url` | Generate a short URL |
| GET | `/url/:shortId` | Redirect to the original URL |
| GET | `/url/analytics/:shortId` | Retrieve URL analytics |

The URL creation and analytics routes are mounted behind role-based middleware in the current server configuration.

### URL Analytics Response

The analytics controller returns a response with this structure:

```json
{
  "totalClicks": 3,
  "analytics": [
    {
      "timestamp": 1733000000000
    }
  ]
}
```

The values above are illustrative, not live project data.

## 🔐 Environment Configuration

**Important:** The current source code uses a hardcoded local MongoDB URI, a fixed port, and a hardcoded JWT signing secret. It does not currently load environment variables.

For a safer configuration, the application should be updated to use `dotenv` and `process.env`.

A recommended `.env.example` file is:

```env
PORT=8001
MONGODB_URI=mongodb://127.0.0.1:27017/short-url
JWT_SECRET=replace_with_a_long_random_secret
```

After adding environment support:

1. Install dotenv:

```bash
npm install dotenv
```

2. Load the environment variables at application startup:

```javascript
require("dotenv").config();
```

3. Replace hardcoded configuration values with `process.env.PORT`, `process.env.MONGODB_URI`, and `process.env.JWT_SECRET`.

4. Keep your actual `.env` file private. Commit `.env.example`, never your real credentials.

## ⚠️ Known Limitations

The current implementation is a learning project and is not production-ready.

Before deployment or use with real accounts, address these issues:

- Replace the hardcoded JWT signing secret with an environment variable and rotate the exposed secret.
- Update authentication middleware to read and verify the authentication token consistently with the login flow.
- Import and configure the role-restriction middleware correctly in the static router.
- Hash passwords before storing them in MongoDB.
- Add input validation and appropriate error handling.
- Add URL validation and safer redirect handling.
- Add automated tests.

## 👩‍💻 Author

**Anjali Sinha**

- GitHub: [@Bitbyanjali](https://github.com/Bitbyanjali)

---

If you find this project useful or have suggestions for improvement, feel free to explore the repository and contribute.