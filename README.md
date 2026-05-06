# 🎫 HelpDeskPro — IT Service Management System

A full-stack, production-ready IT Help Desk built with React (Vite), Node.js/Express, Firebase Firestore, Firebase Auth, and Firebase Storage.

---

## 🏗️ Project Structure

```
helpdesk/
├── frontend/                   # React + Vite app
│   ├── src/
│   │   ├── components/
│   │   │   ├── chat/           # TicketChat (real-time)
│   │   │   ├── common/         # Layout, Avatar, Badge, FileDropzone
│   │   │   ├── notifications/  # NotificationBell
│   │   │   └── ticket/         # TicketCard, TicketFilters, FeedbackWidget
│   │   ├── config/             # firebase.js
│   │   ├── context/            # AuthContext, ThemeContext, NotifContext
│   │   ├── pages/
│   │   │   ├── admin/          # AdminDashboard, Tickets, Users, Analytics, KB
│   │   │   ├── user/           # UserDashboard, NewTicketPage
│   │   │   ├── HomePage.jsx
│   │   │   ├── LoginPage.jsx
│   │   │   ├── RegisterPage.jsx
│   │   │   ├── KnowledgeBasePage.jsx
│   │   │   └── TicketDetailPage.jsx
│   │   ├── store/              # ticketStore.js (Zustand)
│   │   ├── styles/             # globals.css (Tailwind)
│   │   └── utils/              # helpers.js
│   ├── .env.example
│   ├── index.html
│   ├── tailwind.config.js
│   └── vite.config.js
│
├── backend/                    # Node.js + Express API
│   ├── config/                 # firebase.js (Admin SDK), mailer.js
│   ├── controllers/            # ticketController, userController, etc.
│   ├── middleware/             # auth.js, errorHandler.js
│   ├── routes/                 # tickets, users, notifications, analytics
│   ├── scripts/                # seed.js
│   ├── utils/                  # emailTemplates.js
│   ├── .env.example
│   └── server.js
│
├── firestore.rules             # Firestore security rules
├── storage.rules               # Firebase Storage security rules
├── firebase.json               # Firebase project config
├── firestore.indexes.json      # Required composite indexes
└── FIRESTORE_SCHEMA.md         # Full DB schema docs
```

---

## 🚀 Quick Start

### Prerequisites
- Node.js 18+
- Firebase project (Blaze plan for Storage)
- Firebase CLI: `npm install -g firebase-tools`

---

### 1. Firebase Setup

1. Go to [Firebase Console](https://console.firebase.google.com) → Create project
2. Enable **Authentication** → Email/Password provider
3. Enable **Firestore Database** → Start in production mode
4. Enable **Storage**
5. Go to **Project Settings** → **Your apps** → Add web app → copy config
6. Go to **Project Settings** → **Service Accounts** → Generate new private key (for backend)

---

### 2. Frontend Setup

```bash
cd frontend
cp .env.example .env
# Edit .env with your Firebase web app config
npm install
npm run dev
```

**`.env` for frontend:**
```env
VITE_FIREBASE_API_KEY=AIza...
VITE_FIREBASE_AUTH_DOMAIN=your-project.firebaseapp.com
VITE_FIREBASE_PROJECT_ID=your-project-id
VITE_FIREBASE_STORAGE_BUCKET=your-project.appspot.com
VITE_FIREBASE_MESSAGING_SENDER_ID=123456789
VITE_FIREBASE_APP_ID=1:123456789:web:abc123
VITE_API_URL=http://localhost:4000/api
```

---

### 3. Backend Setup

```bash
cd backend
cp .env.example .env
# Edit .env with Firebase Admin SDK credentials + SMTP config
npm install
npm run dev
```

**`.env` for backend:**
```env
PORT=4000
NODE_ENV=development
FIREBASE_PROJECT_ID=your-project-id
FIREBASE_CLIENT_EMAIL=firebase-adminsdk-xxxxx@your-project.iam.gserviceaccount.com
FIREBASE_PRIVATE_KEY="-----BEGIN PRIVATE KEY-----\nYOUR_KEY\n-----END PRIVATE KEY-----\n"
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=your@gmail.com
SMTP_PASS=your_app_password
EMAIL_FROM=HelpDeskPro <noreply@company.com>
FRONTEND_URL=http://localhost:5173
```

---

### 4. Deploy Firebase Rules & Indexes

```bash
cd ..  # project root
firebase login
firebase use --add  # select your project
firebase deploy --only firestore:rules,firestore:indexes,storage
```

---

### 5. Seed Database (optional)

```bash
cd backend
node scripts/seed.js
```

This adds sample KB articles and categories.

---

### 6. Create Your First Admin

1. Register normally via the UI
2. In Firebase Console → Firestore → `users` collection → find your doc
3. Change `role` field from `"user"` to `"admin"`
4. Refresh the app — you'll be redirected to `/admin`

---

## 📋 API Routes

### Tickets
| Method | Route | Auth | Description |
|--------|-------|------|-------------|
| GET | `/api/tickets` | User/Admin | Get tickets (filtered by role) |
| POST | `/api/tickets` | User | Create new ticket |
| GET | `/api/tickets/:id` | Owner/Admin | Get ticket detail |
| PATCH | `/api/tickets/:id` | Owner/Admin | Update ticket |
| DELETE | `/api/tickets/:id` | Admin | Delete ticket |
| GET | `/api/tickets/:id/messages` | Owner/Admin | Get messages |

### Users
| Method | Route | Auth | Description |
|--------|-------|------|-------------|
| GET | `/api/users/me` | User | Get own profile |
| GET | `/api/users` | Admin | List all users |
| GET | `/api/users/stats` | Admin | User statistics |
| PATCH | `/api/users/:uid/role` | Admin | Change user role |
| DELETE | `/api/users/:uid` | Admin | Delete user |

### Notifications
| Method | Route | Auth | Description |
|--------|-------|------|-------------|
| GET | `/api/notifications` | User | Get own notifications |
| PATCH | `/api/notifications/read-all` | User | Mark all as read |
| PATCH | `/api/notifications/:id/read` | User | Mark one as read |
| POST | `/api/notifications/broadcast` | Admin | Broadcast to all users |

### Analytics
| Method | Route | Auth | Description |
|--------|-------|------|-------------|
| GET | `/api/analytics/overview` | Admin | Dashboard stats |

---

## 🧩 Features

### 👤 Users
- Register / Login with Firebase Auth
- Submit tickets with title, description, category, priority, file attachments
- Auto-generated ticket ID (TKT-XXXXXXXX)
- Real-time status tracking
- In-ticket chat with IT staff
- In-app notifications
- Rate resolved tickets (1–5 stars + comment)
- Browse Knowledge Base
- Dark / Light mode

### 🛠️ Admins
- Secure admin-only routes and dashboard
- View all tickets in real-time
- Filter/search by status, priority, category, keyword
- Change ticket status (open → in-progress → resolved → closed)
- Change ticket priority
- Assign tickets to self or other admins
- Chat with customers + add internal notes (hidden from users)
- Analytics dashboard (charts via Recharts)
- Manage KB articles (create, edit, publish/draft)
- Manage users + promote/demote to admin

---

## 🛡️ Security

- Firebase Auth token verification on every API request
- Role-based access (user vs admin) enforced in both middleware and Firestore rules
- Firestore security rules prevent users from reading/writing others' data
- Storage rules enforce file size and type limits
- Rate limiting on all API routes
- Helmet.js HTTP security headers
- CORS restricted to frontend URL

---

## 🎨 Tech Stack

| Layer | Tech |
|-------|------|
| Frontend | React 18, Vite, React Router v6 |
| Styling | Tailwind CSS v3, dark mode |
| State | Zustand (tickets), Context API (auth, theme, notifs) |
| Backend | Node.js, Express 4 |
| Database | Firebase Firestore (real-time) |
| Auth | Firebase Authentication |
| Storage | Firebase Storage |
| Email | Nodemailer |
| Charts | Recharts |
| Validation | Zod |
| Icons | Lucide React |

---

## 📦 Deployment

### Frontend → Firebase Hosting
```bash
cd frontend
npm run build
cd ..
firebase deploy --only hosting
```

### Backend → Railway / Render / Cloud Run
Set environment variables in your deployment platform matching `.env.example`.

---

## 🤝 Contributing
Pull requests welcome. Please open an issue first for major changes.

## 📄 License
MIT
