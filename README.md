# ShareBox — Community Marketplace

A full-stack community marketplace web app where users can **donate**, **trade**, and **share** items with others. Built with **React + Vite**, styled with **Tailwind CSS v4**, and powered by **Firebase** for authentication, database, and hosting.

---

## Table of Contents

- [Features](#features)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Pages & Routes](#pages--routes)
- [Getting Started](#getting-started)
- [Environment Variables](#environment-variables)
- [Firebase Setup](#firebase-setup)
- [Available Scripts](#available-scripts)
- [Deployment](#deployment)
- [Contributing](#contributing)

---

## Features

- **Browse & Search Items** — View all available items with pagination support
- **List an Item** — Post items for donation or trade, with image upload via ImgBB API
- **Google Authentication** — Secure sign-in via Firebase Google OAuth
- **Real-Time Chat** — Message other users directly through transaction-based chat
- **Dashboard** — Manage your listed items and view incoming/outgoing requests
- **Profile Management** — Update contact info and view personal activity
- **Dark / Light Theme** — Persistent theme toggle with smooth transitions
- **Protected Routes** — Auth-gated pages (Add Item, Dashboard, Profile, Chat)
- **Responsive Design** — Mobile-first layout using Tailwind CSS
- **404 Handling** — Custom Not Found page for unmatched routes

---

## Tech Stack

| Layer | Technology |
|---|---|
| Framework | React 19 + Vite 7 |
| Styling | Tailwind CSS v4 |
| Routing | React Router DOM v7 |
| Backend / DB | Firebase Firestore |
| Authentication | Firebase Auth (Google OAuth) |
| Image Hosting | ImgBB API |
| Icons | Lucide React |
| Hosting | Firebase Hosting |
| Linting | ESLint 9 |

---

## Project Structure

```
sharebox-app/
├── public/                  # Static assets
├── src/
│   ├── assets/              # Images and static resources
│   ├── components/          # Reusable UI components
│   │   ├── Footer.jsx
│   │   ├── ItemCard.jsx
│   │   ├── Navbar.jsx
│   │   ├── ProtectedRoute.jsx
│   │   ├── ThemeSetting.jsx
│   │   └── ThemeToggle.jsx
│   ├── context/             # React context providers
│   │   ├── AuthContext.jsx  # Firebase auth state
│   │   └── ThemeContext.jsx # Light/dark theme state
│   ├── pages/               # Page-level components
│   │   ├── Home.jsx
│   │   ├── Items.jsx
│   │   ├── ItemDetails.jsx
│   │   ├── AddItem.jsx
│   │   ├── Dashboard.jsx
│   │   ├── Profile.jsx
│   │   ├── Chat.jsx
│   │   ├── Auth.jsx
│   │   ├── About.jsx
│   │   ├── Contact.jsx
│   │   ├── Terms.jsx
│   │   ├── Privacy.jsx
│   │   └── NotFound.jsx
│   ├── services/            # Firebase & API service layer
│   │   ├── firebase.js      # Firebase init & exports
│   │   ├── itemService.js   # CRUD operations for items
│   │   └── transactionService.js # Transaction & messaging logic
│   ├── utils/
│   │   └── addTestData.js
│   ├── App.jsx              # Root component & route definitions
│   ├── App.css
│   ├── main.jsx             # React DOM entry point
│   └── index.css
├── firebase.json            # Firebase Hosting config
├── index.html
├── vite.config.js
├── package.json
└── eslint.config.js
```

---

## Pages & Routes

| Path | Page | Protected |
|---|---|---|
| `/` | Home | No |
| `/items` | Browse Items | No |
| `/item/:id` | Item Details | No |
| `/auth` | Sign In / Sign Up | No |
| `/about` | About | No |
| `/contact` | Contact | No |
| `/terms` | Terms of Service | No |
| `/privacy` | Privacy Policy | No |
| `/add-item` | Add New Item | Yes |
| `/dashboard` | User Dashboard | Yes |
| `/profile` | User Profile | Yes |
| `/chat` | Chat List | Yes |
| `/chat/:transactionId` | Chat Conversation | Yes |
| `*` | 404 Not Found | No |

---

## Getting Started

### Prerequisites

- **Node.js** v18 or higher
- **npm** v9 or higher
- A **Firebase** project
- An **ImgBB** account and API key

### Installation

1. **Clone the repository**

   ```bash
   git clone https://github.com/Karthik8402/sharebox-marketplace.git
   cd sharebox-marketplace/sharebox-app
   ```

2. **Install dependencies**

   ```bash
   npm install
   ```

3. **Configure environment variables** (see below)

4. **Start the development server**

   ```bash
   npm run dev
   ```

   The app will be available at `http://localhost:5173`.

---

## Environment Variables

Create a `.env` file in the `sharebox-app/` root directory with the following keys:

```env
VITE_FIREBASE_API_KEY=your_firebase_api_key
VITE_FIREBASE_AUTH_DOMAIN=your_project.firebaseapp.com
VITE_FIREBASE_PROJECT_ID=your_project_id
VITE_FIREBASE_STORAGE_BUCKET=your_project.appspot.com
VITE_FIREBASE_MESSAGING_SENDER_ID=your_sender_id
VITE_FIREBASE_APP_ID=your_app_id
VITE_IMGBB_API_KEY=your_imgbb_api_key
```

> **Never commit your `.env` file.** It is already listed in `.gitignore`.

---

## Firebase Setup

1. Go to the [Firebase Console](https://console.firebase.google.com/) and create a new project.
2. Enable **Authentication** → Sign-in method → **Google**.
3. Enable **Firestore Database** and set up the following collections:
   - `users` — stores user profile documents
   - `items` — stores item listings
   - `transactions` — stores trade/donation requests, with a nested `messages` subcollection for chat
4. Deploy **Firestore Security Rules** appropriate for your use case.
5. Copy your Firebase config values into the `.env` file.

---

## Available Scripts

```bash
# Start development server with HMR
npm run dev

# Build for production
npm run build

# Preview the production build locally
npm run preview

# Run ESLint checks
npm run lint
```

---

## Deployment

The project is configured for **Firebase Hosting**.

1. Install the Firebase CLI:

   ```bash
   npm install -g firebase-tools
   ```

2. Log in and initialise (already configured via `firebase.json`):

   ```bash
   firebase login
   ```

3. Build and deploy:

   ```bash
   npm run build
   firebase deploy
   ```

---

## Contributing

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/your-feature`
3. Commit your changes: `git commit -m "feat: add your feature"`
4. Push to the branch: `git push origin feature/your-feature`
5. Open a Pull Request

---

*Built as a Web Programming college project.*
