
# 🎓 LearnSphere – The AI Learning Companion

> “Learning should feel personal, adaptive, and fun — not one-size-fits-all.”

![License](https://img.shields.io/badge/license-MIT-blue.svg)
![Tech Stack](https://img.shields.io/badge/stack-MERN-green)
![AI](https://img.shields.io/badge/powered%20by-OpenAI%20API-orange)

---

## 🌍 Overview

**LearnSphere** is an **AI-powered learning companion** that transforms traditional studying into an interactive, personalized experience.  
It helps learners understand topics deeply through **AI tutoring, smart quizzes, adaptive learning paths, and visual summaries**.

Whether you're a student, educator, or self-learner — LearnSphere becomes your personal **AI study partner**. 💡

---

## ✨ Key Features

### 🧠 1. AI Tutor
Chat with your personal tutor — ask questions, get explanations, and generate examples instantly.

```

"Explain binary search in simple terms."
"Create 3 quiz questions on React Hooks."

```

---

### 🧩 2. Smart Quiz Generator
- Upload notes, topics, or PDFs.  
- AI generates **MCQs, True/False, Short Answers** automatically.  
- Tracks accuracy and suggests weak topics.

---

### 🧭 3. Adaptive Learning Paths
- Set your goal (e.g. *"Learn JavaScript in 20 days"*)  
- AI creates a personalized daily plan with lessons & quizzes.

---

### 📚 4. Visual Learning Summaries
- Converts topics into **mind maps**, **infographics**, and **concept flashcards**.
- Export as PDF or revision cards.

---

### 👨‍🏫 5. Educator Dashboard
- Upload materials → AI auto-generates assignments & question banks.
- Track students’ progress visually with charts.

---

### 🕹️ 6. Peer Arena *(Phase 2)*
- Compete in quiz battles with friends.
- Earn badges and leaderboard points. 🏅

---

## ⚙️ Tech Stack

| Layer | Technology |
|--------|-------------|
| **Frontend** | React.js / Next.js, TailwindCSS, Framer Motion |
| **Backend** | Node.js, Express.js |
| **Database** | MongoDB + Mongoose |
| **AI Engine** | OpenAI API / LangChain |
| **Auth** | Firebase Auth / JWT |
| **Storage** | Firebase / AWS S3 |
| **Visualization** | Chart.js, Mermaid.js |
| **Deployment** | Vercel (frontend), Railway / Render (backend) |

---

## 🗂️ Folder Structure



learnsphere/
│
├── client/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── context/
│   │   ├── store/
│   │   ├── services/
│   │   ├── utils/
│   │   ├── App.js
│   │   └── index.js
│   └── package.json
│
├── server/
│   ├── src/
│   │   ├── config/
│   │   ├── controllers/
│   │   ├── routes/
│   │   ├── models/
│   │   ├── middlewares/
│   │   ├── services/
│   │   └── server.js
│   └── package.json
│
└── README.md

````

---

## 🧠 Database Models

### `User`
```js
{
  name: String,
  email: String,
  password: String,
  role: { type: String, enum: ["student", "teacher"], default: "student" },
  learningGoals: [String],
  completedTopics: [String],
  progress: Number,
  createdAt: Date
}
````

### `Quiz`

```js
{
  topic: String,
  questions: [{
    question: String,
    options: [String],
    correctAnswer: String
  }],
  createdBy: ObjectId,
  difficulty: String,
  createdAt: Date
}
```

### `LearningPath`

```js
{
  userId: ObjectId,
  topic: String,
  timeline: Number,
  modules: [String],
  progress: Number
}
```

---

## 🔐 Environment Variables

```
PORT=5000
MONGO_URI=your_mongodb_uri
JWT_SECRET=your_secret_key
OPENAI_API_KEY=your_key
FIREBASE_KEY=your_key
```

---

## 🚀 Setup & Installation

### 1️⃣ Clone the repository

```bash
git clone https://github.com/yourusername/learnsphere.git
cd learnsphere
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

### 4️⃣ Add `.env` files in both `client/` and `server/` folders with your credentials.

---

## ⚡ API Endpoints

| Method | Route                    | Description                   |
| ------ | ------------------------ | ----------------------------- |
| `POST` | `/api/auth/register`     | Register new user             |
| `POST` | `/api/auth/login`        | Login user                    |
| `POST` | `/api/quiz/generate`     | Generate AI-powered quiz      |
| `POST` | `/api/learnpath/create`  | Create adaptive learning path |
| `GET`  | `/api/user/progress/:id` | Fetch user progress           |
| `POST` | `/api/summary/generate`  | Generate visual summaries     |

---

## 💰 Monetization Plan

| Tier      | Features                           | Price      |
| --------- | ---------------------------------- | ---------- |
| 🆓 Free   | AI chat, limited quizzes           | ₹0         |
| 🚀 Pro    | Unlimited tutor, adaptive learning | ₹299/month |
| 🏫 School | Multi-student teacher dashboard    | ₹4999/year |

💵 Revenue Streams:

* Subscription plans
* Institutional packages
* Affiliate course integration

---

## 📈 Roadmap

| Phase         | Focus                           | Duration |
| ------------- | ------------------------------- | -------- |
| 🎯 Phase 1    | MVP (AI Tutor + Quiz Generator) | 5 weeks  |
| 📊 Phase 2    | Adaptive Path + Visualization   | 4 weeks  |
| 👩‍🏫 Phase 3 | Educator Dashboard              | 3 weeks  |
| 🕹️ Phase 4   | Gamified Peer Arena             | 2 weeks  |

---

## 🧰 Libraries & Tools

* **Frontend:** React, TailwindCSS, Zustand, Framer Motion
* **Backend:** Node.js, Express.js
* **AI:** OpenAI GPT-5, LangChain
* **Visualization:** Chart.js, Mermaid.js
* **Testing:** Jest, Supertest
* **Auth:** Firebase / JWT
* **Docs:** Markdown, Mermaid

---

## 🎯 Target Audience

* Students (school & college)
* Tutors / Educators
* EdTech startups
* Self-learners preparing for competitive exams

---

## 🌟 Vision Statement

> “LearnSphere makes learning adaptive, visual, and intelligent — so no learner ever feels left behind.”

---

## 💡 Future Enhancements

* 🎙️ Voice-based learning (“Hey LearnSphere, teach me React Hooks”)
* 📝 Notes → Flashcards / Quiz generator
* 🧾 AI-based grading system for educators
* 📱 Mobile app (React Native / Flutter)

---

## 📜 License

Licensed under the **MIT License** — open for personal and educational use.

---

## 👨‍💻 Creator

**Bodheesh V C**
Backend Developer | Educator | Tech Storyteller
🌐 [Hashnode](https://hashnode.com/@bodheesh)
📺 [YouTube – BodhiTechTalks](https://youtube.com/@bodhitechtalks)
📧 [bodheeshvc@gmail.com](mailto:bodheeshvc@gmail.com)

---

> 💬 *"Learn not harder, but smarter — with LearnSphere."*

