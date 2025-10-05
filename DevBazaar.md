# 🛍️ DevBazaar – Marketplace for Developers & Designers

**Empowering Indian developers to buy, sell, and collaborate on real-world projects.**

---

## 🌟 Overview

**DevBazaar** is a community-driven marketplace where developers and designers can:

* Upload and sell **source codes, UI/UX designs, and complete projects**
* Buy ready-to-use **project templates, APIs, and Figma designs**
* Collaborate with others to build and earn together
* Earn money from their creativity — while the platform takes a small commission per transaction

The goal is to build **India’s first creator economy platform for developers**, combining the essence of **CodeCanyon**, **GitHub**, and **Gumroad**, but with an **Indian-first** focus (local pricing, community, and Razorpay/UPI integration).

---

## 🧱 Core Features (MVP)

### 👨‍💻 Developer Features

* Upload project (with title, price, description, category, tech stack)
* Preview project (screenshots, demo link)
* Sell project source code (ZIP or GitHub link)
* Earn money (Razorpay Wallet payout)
* Manage uploads, analytics, and sales

### 🎨 Designer Features

* Upload & sell Figma UI/UX kits or design systems
* Showcase design previews and live prototypes

### 💰 Buyer Features

* Browse projects by category, stack, or price
* Secure UPI-based payment
* Instant access/download after purchase
* Rate & review purchases

### 🧑‍🤝‍🧑 Community Features

* Verified sellers
* Comments and discussion under projects
* Leaderboards (Top Developer of the Month)
* Request collaboration option

---

## ⚙️ Tech Stack

| Layer                 | Technology                                                     |
| --------------------- | -------------------------------------------------------------- |
| **Frontend**          | React.js (with Vite or Next.js), TailwindCSS, Zustand or Redux |
| **Backend**           | Node.js + Express.js                                           |
| **Database**          | MongoDB (Mongoose ORM)                                         |
| **Storage**           | Firebase Storage or AWS S3 (for project files & images)        |
| **Auth**              | JWT + bcrypt (email/password)                                  |
| **Payments**          | Razorpay (for INR/UPI payments)                                |
| **Hosting**           | Vercel (Frontend), Render / Railway (Backend), MongoDB Atlas   |
| **Optional (Future)** | Socket.io for live collabs, AI tools for project summaries     |

---

## 🗂️ Folder Structure (Suggested)

```
devbazaar/
│
├── client/                      # Frontend (React/Next.js)
│   ├── src/
│   │   ├── components/          # Reusable UI components
│   │   ├── pages/               # Route pages (Home, Upload, Profile, etc.)
│   │   ├── hooks/               # Custom hooks (useAuth, useFetch)
│   │   ├── store/               # Zustand/Redux store
│   │   ├── utils/               # Helper functions
│   │   ├── services/            # API call functions (axios)
│   │   ├── assets/              # Images, icons
│   │   ├── App.js
│   │   ├── index.js
│   │
│   ├── public/
│   ├── package.json
│
├── server/                      # Backend (Node.js + Express)
│   ├── src/
│   │   ├── config/              # DB, environment, constants
│   │   ├── controllers/         # Business logic
│   │   ├── models/              # Mongoose schemas
│   │   ├── routes/              # Express routes
│   │   ├── middlewares/         # Auth, file upload, error handling
│   │   ├── utils/               # Helper utilities
│   │   ├── server.js
│   │
│   ├── package.json
│
├── .env                         # Environment variables
├── README.md
└── LICENSE
```

---

## 🧩 Database Schema (Mongoose Models)

### 1. `User`

```js
{
  name: String,
  email: String,
  password: String,
  avatar: String,
  role: { type: String, enum: ["buyer", "seller"], default: "buyer" },
  walletBalance: { type: Number, default: 0 },
  createdAt: Date
}
```

### 2. `Project`

```js
{
  title: String,
  description: String,
  techStack: [String],
  price: Number,
  category: String,
  previewImage: String,
  demoLink: String,
  fileURL: String,
  seller: { type: ObjectId, ref: "User" },
  ratings: [{ user: ObjectId, rating: Number, comment: String }],
  downloads: Number,
  createdAt: Date
}
```

### 3. `Transaction`

```js
{
  buyer: { type: ObjectId, ref: "User" },
  seller: { type: ObjectId, ref: "User" },
  project: { type: ObjectId, ref: "Project" },
  amount: Number,
  status: String, // success | failed | refunded
  createdAt: Date
}
```

---

## 🔐 Environment Variables (`.env`)

```
PORT=5000
MONGO_URI=your_mongodb_uri
JWT_SECRET=your_secret_key
RAZORPAY_KEY_ID=your_key
RAZORPAY_KEY_SECRET=your_secret
FIREBASE_BUCKET=your_firebase_bucket_url
```

---

## 🚀 Setup & Installation

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/yourusername/devbazaar.git
cd devbazaar
```

### 2️⃣ Backend Setup

```bash
cd server
npm install
npm run dev
```

### 3️⃣ Frontend Setup

```bash
cd client
npm install
npm start
```

---

## 🧭 API Endpoints (Sample)

| Method | Endpoint               | Description           |
| ------ | ---------------------- | --------------------- |
| `POST` | `/api/auth/signup`     | Register new user     |
| `POST` | `/api/auth/login`      | Login user            |
| `POST` | `/api/projects/upload` | Upload project        |
| `GET`  | `/api/projects`        | Get all projects      |
| `GET`  | `/api/projects/:id`    | Get single project    |
| `POST` | `/api/payment/order`   | Create Razorpay order |
| `POST` | `/api/payment/verify`  | Verify payment        |

---

## 💸 Revenue Model

* Platform commission: 10–15% per transaction
* Featured listing fee (₹199–₹499)
* Future premium membership plans (analytics, unlimited uploads)

---

## 🧠 Future Enhancements

* AI auto-summary of code/projects
* Plagiarism detection for uploaded projects
* Chat + collaboration space
* Multi-currency support for global expansion
* NFT-style project ownership tracking

---

## 🧰 Tools & Libraries

* **Frontend:** React, TailwindCSS, Axios, Zustand
* **Backend:** Express, Mongoose, Multer, JWT, bcrypt
* **Payments:** Razorpay SDK
* **Storage:** Firebase or AWS S3
* **Dev Tools:** Nodemon, ESLint, Prettier, dotenv

---

## 🧑‍💻 Contribution Guide

1. Fork the repository
2. Create your feature branch: `git checkout -b feature/awesome-feature`
3. Commit your changes: `git commit -m "Add awesome feature"`
4. Push to the branch: `git push origin feature/awesome-feature`
5. Open a Pull Request 🎉

---

## 📜 License

This project is licensed under the **MIT License** — feel free to use, modify, and distribute.

---

## ❤️ Support & Community

Join our **DevBazaar Discord Community** (coming soon!)
Connect, collaborate, and grow with other developers.

---

## 📧 Contact

**Founder:** [Bodheesh V C](https://linkedin.com/in/bodheeshvc)
📮 Email: [devbazaar.team@gmail.com](mailto:devbazaar.team@gmail.com)
📢 YouTube: [BodhiTechTalks](https://youtube.com/@bodhitechtalks)

---

## ✨ Vision Statement

> “Empowering every Indian developer to turn their projects into income,
> and every learner to find inspiration, collaboration, and opportunity.”

---
