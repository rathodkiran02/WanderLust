# 🌍 WanderLust — Holiday Rentals, Cabins, Beach Houses & More

<p align="center">
  <img src="https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white"/>
  <img src="https://img.shields.io/badge/Express.js-000000?style=for-the-badge&logo=express&logoColor=white"/>
  <img src="https://img.shields.io/badge/MongoDB-4EA94B?style=for-the-badge&logo=mongodb&logoColor=white"/>
  <img src="https://img.shields.io/badge/EJS-B4CA65?style=for-the-badge&logo=ejs&logoColor=black"/>
  <img src="https://img.shields.io/badge/Bootstrap-563D7C?style=for-the-badge&logo=bootstrap&logoColor=white"/>
  <img src="https://img.shields.io/badge/Cloudinary-3448C5?style=for-the-badge&logo=cloudinary&logoColor=white"/>
</p>

> A full-stack web application inspired by Airbnb, where users can **explore**, **list**, and **review** vacation accommodations — houses, villas, cabins, beach houses, and more.

---

## 📋 Table of Contents

- [About the Project](#about-the-project)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
  - [Prerequisites](#prerequisites)
  - [Installation](#installation)
  - [Environment Variables](#environment-variables)
  - [Running the App](#running-the-app)
- [Usage](#usage)
- [Screenshots](#screenshots)
- [API Routes](#api-routes)
- [Deployment](#deployment)
- [Contributing](#contributing)
- [License](#license)
- [Contact](#contact)

---

## 🧭 About the Project

**WanderLust** is a comprehensive full-stack web application that simulates an Airbnb-like marketplace for vacation rentals. Users can browse a diverse range of accommodation listings, post their own properties, leave reviews, and interact with an interactive map to explore property locations in real time.

The project follows the **MVC (Model-View-Controller)** architectural pattern and demonstrates end-to-end web development — from database design and RESTful routing to authentication, file uploads, and map integration.

---

## ✨ Features

- 🏠 **Browse Listings** — View all available rental properties with images, prices, and locations
- ➕ **Create Listings** — Authenticated users can add their own property with details and images
- ✏️ **Edit & Delete** — Owners can update or remove their own listings (authorization protected)
- ⭐ **Reviews & Ratings** — Users can post and delete reviews on listings
- 🔐 **User Authentication** — Secure signup, login, and logout using Passport.js (local strategy)
- 🗺️ **Interactive Maps** — Real-time property location view powered by the Mapbox API
- 📸 **Image Upload** — Property images stored securely on Cloudinary
- 🛡️ **Authorization** — Only listing owners can edit/delete their own listings; only review authors can delete their reviews
- 📱 **Responsive Design** — Mobile-friendly UI built with Bootstrap 5
- ✅ **Form Validation** — Both client-side and server-side validation with Joi
- 🚨 **Flash Messages** — User-friendly success and error notifications
- 🔒 **Session Management** — Persistent sessions using `connect-mongo`

---

## 🛠️ Tech Stack

| Layer       | Technology                          |
|-------------|-------------------------------------|
| **Frontend**  | HTML5, CSS3, Bootstrap 5, EJS       |
| **Backend**   | Node.js, Express.js                 |
| **Database**  | MongoDB, Mongoose                   |
| **Auth**      | Passport.js (passport-local, passport-local-mongoose) |
| **Maps**      | Mapbox GL JS / Mapbox Geocoding API |
| **Storage**   | Cloudinary + Multer                 |
| **Sessions**  | express-session + connect-mongo     |
| **Validation**| Joi                                 |
| **Deployment**| Render + MongoDB Atlas              |

---

## 📁 Project Structure

```
WanderLust/
│
├── controllers/
│   ├── listings.js        # Logic for listing CRUD operations
│   ├── reviews.js         # Logic for review creation/deletion
│   └── users.js           # Logic for signup/login/logout
│
├── models/
│   ├── listing.js         # Mongoose schema for listings
│   ├── review.js          # Mongoose schema for reviews
│   └── user.js            # Mongoose schema for users (with passport-local-mongoose)
│
├── routes/
│   ├── listing.js         # Express router for /listings routes
│   ├── review.js          # Express router for review routes
│   └── user.js            # Express router for auth routes
│
├── views/
│   ├── layouts/           # Boilerplate layout (header/footer)
│   ├── listings/          # EJS templates for listings (index, show, new, edit)
│   ├── users/             # EJS templates for login and signup
│   └── includes/          # Reusable partials (navbar, flash, footer)
│
├── public/
│   ├── css/               # Custom stylesheets
│   └── js/                # Client-side JS (map init, validation)
│
├── utils/
│   ├── ExpressError.js    # Custom error class
│   └── wrapAsync.js       # Async error wrapper middleware
│
├── middleware.js           # Custom middleware (isLoggedIn, isOwner, isReviewAuthor)
├── schema.js               # Joi validation schemas
├── cloudConfig.js          # Cloudinary & Multer configuration
├── app.js                  # Main Express app entry point
├── .env                    # Environment variables (not committed)
├── package.json
└── README.md
```

---

## 🚀 Getting Started

### Prerequisites

Make sure you have the following installed on your machine:

- [Node.js](https://nodejs.org/) (v16 or above)
- [npm](https://www.npmjs.com/)
- [MongoDB](https://www.mongodb.com/) (local) or a [MongoDB Atlas](https://www.mongodb.com/atlas) cluster
- A [Cloudinary](https://cloudinary.com/) account (free tier works)
- A [Mapbox](https://www.mapbox.com/) account for the map token

---

### Installation

1. **Clone the repository**

```bash
git clone https://github.com/rathodkiran02/WanderLust.git
cd WanderLust
```

2. **Install dependencies**

```bash
npm install
```

---

### Environment Variables

Create a `.env` file in the root directory and add the following:

```env
# MongoDB Connection String
ATLASDB_URL=your_mongodb_connection_string

# Session Secret
SECRET=your_super_secret_session_key

# Cloudinary Configuration
CLOUD_NAME=your_cloudinary_cloud_name
CLOUD_API_KEY=your_cloudinary_api_key
CLOUD_API_SECRET=your_cloudinary_api_secret

# Mapbox Token
MAP_TOKEN=your_mapbox_access_token
```

> ⚠️ **Never commit your `.env` file.** It is already listed in `.gitignore`.

---

### Running the App

**If using a local MongoDB instance**, make sure MongoDB is running first:

```bash
# Linux/macOS
sudo systemctl start mongod

# macOS (Homebrew)
brew services start mongodb-community
```

**Start the development server:**

```bash
nodemon app.js
```

Or without nodemon:

```bash
node app.js
```

The app will be available at: **[http://localhost:8080/listings](http://localhost:8080/listings)**

---

## 💻 Usage

Once the app is running:

1. **Browse listings** at `/listings` — no login required
2. **Sign up** for a new account at `/signup`
3. **Log in** at `/login`
4. **Create a new listing** at `/listings/new` (requires login)
5. **View a listing** at `/listings/:id` — includes the interactive map and reviews section
6. **Edit or delete** your own listing (owners only)
7. **Leave a review** on any listing (requires login)
8. **Delete your review** (review authors only)

---

## 🗺️ API Routes

### Listings

| Method | Route                    | Description               | Auth Required |
|--------|--------------------------|---------------------------|---------------|
| GET    | `/listings`              | Show all listings         | No            |
| POST   | `/listings`              | Create a new listing      | Yes           |
| GET    | `/listings/new`          | Render new listing form   | Yes           |
| GET    | `/listings/:id`          | Show a specific listing   | No            |
| PUT    | `/listings/:id`          | Update a listing          | Yes (Owner)   |
| DELETE | `/listings/:id`          | Delete a listing          | Yes (Owner)   |
| GET    | `/listings/:id/edit`     | Render edit form          | Yes (Owner)   |

### Reviews

| Method | Route                                     | Description            | Auth Required      |
|--------|-------------------------------------------|------------------------|--------------------|
| POST   | `/listings/:id/reviews`                   | Create a new review    | Yes                |
| DELETE | `/listings/:id/reviews/:reviewId`         | Delete a review        | Yes (Review Author)|

### Users

| Method | Route       | Description          |
|--------|-------------|----------------------|
| GET    | `/signup`   | Render signup form   |
| POST   | `/signup`   | Register new user    |
| GET    | `/login`    | Render login form    |
| POST   | `/login`    | Log in user          |
| GET    | `/logout`   | Log out user         |

---

## ☁️ Deployment

This project is deployed using:

- **Backend Hosting:** [Render](https://render.com/)
- **Database:** [MongoDB Atlas](https://www.mongodb.com/atlas)
- **Image Hosting:** [Cloudinary](https://cloudinary.com/)

To deploy yourself on Render:

1. Push your code to GitHub
2. Create a new **Web Service** on Render, connect your repo
3. Set the **Build Command** to `npm install` and **Start Command** to `node app.js`
4. Add all your environment variables from `.env` under the **Environment** tab in Render's dashboard

---

## 🤝 Contributing

Contributions are welcome! To contribute:

1. Fork the repository
2. Create a new branch: `git checkout -b feature/your-feature-name`
3. Commit your changes: `git commit -m "Add: your feature"`
4. Push to your branch: `git push origin feature/your-feature-name`
5. Open a **Pull Request**

Please make sure your code follows the existing style and all routes are properly tested before submitting.

---

## 📄 License

This project is licensed under the **MIT License**. See the [LICENSE](LICENSE) file for details.

---

## 📬 Contact

**Kiran Rathod**

- GitHub: [@rathodkiran02](https://github.com/rathodkiran02)

---

<p align="center">Made with ❤️ by Kiran Rathod</p>
