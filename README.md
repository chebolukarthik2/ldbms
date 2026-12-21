<div align="center">

# 📚 LDBMS

### The library desk, minus the desk.

**Manage the collection, issue and return books, and let students track what they've borrowed — all from one dashboard.**

[![Made with React](https://img.shields.io/badge/Frontend-React-61DAFB?style=for-the-badge&logo=react&logoColor=white)](https://react.dev)
[![Powered by Supabase](https://img.shields.io/badge/Backend-Supabase-3FCF8E?style=for-the-badge&logo=supabase&logoColor=white)](https://supabase.com)
[![Deployed on Vercel](https://img.shields.io/badge/Hosted_on-Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white)](https://vercel.com)
[![TypeScript](https://img.shields.io/badge/TypeScript-100%25-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org)

<br/>

[✨ Live Demo](https://ldbms.vercel.app/) · [🚀 Quick Start](#-quick-start) · [🏗️ Architecture](#️-architecture) · [📸 Screenshots](#-screenshots)

</div>

---

## 🎯 What is LDBMS?

LDBMS is a full-stack **Library Management System** built for two kinds of people: the ones who *run* the library, and the ones who *borrow* from it.

- 📚 **Admins** manage the collection, issue and return books, and keep track of every student in the system.
- 🧑‍🎓 **Students** register themselves, browse the library, and see exactly which books they currently hold.

No paper registers. No "check at the desk next week." No lost due-date slips.

---

## ⚡ Features

| | |
|---|---|
| 🔐 **Secure Auth** | Admin and student login, powered by Supabase Auth |
| 🧑‍🎓 **Self-Registration** | Students sign up themselves — no manual account creation |
| 📚 **Book Management** | Add, edit, and organize the library collection from the admin panel |
| 🔄 **Issue & Return** | Handle borrowing and returns from one dashboard |
| 📊 **Admin Dashboard** | Manage books, circulation, and students in a single view |
| 📖 **Student Dashboard** | Browse the library and track borrowed books |
| 🛡️ **Role-Based Access** | Admin and student experiences kept strictly separate |

---

## 🛠️ Tech Stack

<div align="center">

| Layer | Technology |
|---|---|
| **Frontend** | React · TypeScript · Vite · Tailwind CSS · shadcn/ui · React Router · TanStack Query |
| **Backend** | Supabase (PostgreSQL database, Auth, Edge Functions) |
| **Hosting** | Vercel (frontend) + Supabase Cloud (backend) |

</div>

---

## 🏗️ Architecture

The frontend and backend deploy independently but stay wired together through Supabase environment variables:

```text
   LDBMS Frontend
          │
          ▼
        Vercel  ──────────────  Supabase URL + anon key
          │
          ▼
    Supabase Cloud
          │
          ├── PostgreSQL   ✅
          ├── Auth         ✅
          └── Edge Functions ✅
```

The project is split the way a library actually runs:

- **Pages** → `src/pages/` — auth redirect, login, student registration, admin & student dashboards
- **Data layer** → `src/lib/store.ts` — every Supabase call in one place
- **Supabase client** → `src/integrations/supabase/` — typed client + generated types
- **Backend** → `supabase/` — Edge Functions and database migrations

---

## 🚀 Quick Start

```bash
# 1. Clone it
git clone git@github.com:chebolukarthik2/ldbms.git
cd ldbms

# 2. Install dependencies
npm install

# 3. Add your Supabase credentials to a .env file
#    VITE_SUPABASE_URL        → your Supabase project URL
#    VITE_SUPABASE_ANON_KEY   → your Supabase anon key

# 4. Run the app
npm run dev
```

Open **http://localhost:5173** and you're in. 🎉

---

## ☁️ Deploying Your Own

LDBMS ships ready to deploy: **Vercel** for the frontend, **Supabase Cloud** for the backend.

### 1️⃣ Push to GitHub
```bash
git init && git add . && git commit -m "Initial commit: LDBMS"
git branch -M main && git remote add origin <your-repo-url>
git push -u origin main
```

### 2️⃣ Import into Vercel
1. [vercel.com/new](https://vercel.com/new) → import your repo
2. Vercel reads `vercel.json` automatically (SPA routing included) — no manual build config needed
3. Add your Supabase environment variables (project URL + anon key) in Settings → Environment Variables

4. Hit **Deploy** 🚀

> **Backend note:** database schema, auth, and Edge Functions are managed through [Lovable](https://lovable.dev) and sync automatically to Supabase Cloud. Frontend changes (UI, pages, logic) are made locally and redeploy on every push to `main`.

---

## 📸 Screenshots

> 👉 Want to see it in action? **[Try the live demo](https://ldbms.vercel.app/)**

### 🧑‍💼 Admin Dashboard
Manage the collection, issue and return books, and view every registered student from one panel.

### 🧑‍🎓 Student Dashboard
Browse the library and see borrowed books at a glance after a quick self-registration.

---

## 🔒 Security Notes

- Admin and student access is separated by role-based control on Supabase Auth
- Supabase keys live in environment variables only — never in source control
- `.env` files are git-ignored by default

---

## 📄 License

Free to use, fork, and build on. Academic project turned real product — do something cool with it.

<div align="center">

**Built with 📚 for librarians who'd rather shelve books than chase due dates.**

</div>
