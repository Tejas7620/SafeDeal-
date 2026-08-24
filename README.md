# SafeDeal AI 🛡️

> **Buy. Sell. Verify. Trust.**

India's AI-Powered Scam-Free Marketplace — a full-stack MERN application with real-time AI scam detection, OTP-based product handover, trust scores, secure payment simulation, and admin monitoring.

---

## 🚀 Features

| Feature | Description |
|---------|-------------|
| 🤖 AI Scam Detection | Every chat message scanned with rule-based AI (+ optional Gemini API) |
| 🔐 Secure Payment Hold | Payment locked in escrow simulation until OTP confirmed |
| 📱 OTP Handover | 6-digit OTP generated for physical product handover |
| ⭐ Trust Score | Dynamic score (0–100) based on verifications, deals, and warnings |
| 👨‍💼 Admin Dashboard | Charts, user management, dispute resolution, scam radar |
| 🚨 Scam Radar | Admin sees scam type distribution (QR, Army, OTP, Advance, etc.) |
| 🎓 Student Verified | Campus marketplace badge for student users |
| 📄 Deal Contract | Auto-generated contract before payment lock |
| ❄️ Emergency Freeze | Buyer can freeze a suspicious deal instantly |
| 📍 Safe Meetups | Pune-specific safe handover location suggestions |
| 📚 Scam Education | Educational cards for 6 major scam types |

---

## 🛠 Tech Stack

### Frontend
- React 18 + Vite
- Tailwind CSS with custom neon/glassmorphism theme
- Framer Motion (page transitions + animations)
- React Router DOM v6
- Axios (with JWT interceptor)
- React Hot Toast
- Lucide React icons
- Recharts (admin dashboard charts)

### Backend
- Node.js + Express.js
- MongoDB + Mongoose
- JWT Authentication
- bcryptjs
- Multer (image upload ready)
- CORS + dotenv

---

## 📁 Folder Structure

```
SadeDeal/
├── client/                 # React frontend
│   ├── src/
│   │   ├── api/            # Axios instance
│   │   ├── components/     # 11 reusable components
│   │   ├── context/        # AuthContext
│   │   └── pages/          # 16 pages
│   ├── .env
│   └── package.json
│
└── server/                 # Express backend
    ├── config/             # MongoDB connection
    ├── controllers/        # 7 controller files
    ├── middleware/         # Auth, admin, error
    ├── models/             # 6 Mongoose models
    ├── routes/             # 7 route files
    ├── utils/              # generateToken, detectScam, trustScore, OTP
    ├── seed.js             # Database seeder
    ├── .env
    └── package.json
```

---

## ⚙️ Setup Steps

### Prerequisites
- Node.js v18+
- MongoDB Atlas account (free tier works)

### 1. Clone and Setup

```bash
# Navigate to server
cd SadeDeal/server

# Copy env
cp .env.example .env
# Edit .env and add your MONGO_URI

# Install dependencies
npm install
```

```bash
# Navigate to client
cd SadeDeal/client

# Copy env
cp .env.example .env

# Install dependencies
npm install
```

### 2. Configure Environment Variables

**server/.env**
```env
PORT=5000
MONGO_URI=mongodb+srv://<user>:<pass>@cluster.mongodb.net/safedeal
JWT_SECRET=your_secret_key_here
GEMINI_API_KEY=           # Optional - for Gemini AI
CLIENT_URL=http://localhost:5173
```

**client/.env**
```env
VITE_API_URL=http://localhost:5000/api
```

### 3. Seed the Database

```bash
cd server
npm run seed
```

### 4. Run the Application

**Terminal 1 — Backend:**
```bash
cd server
npm run dev
# Server starts on http://localhost:5000
```

**Terminal 2 — Frontend:**
```bash
cd client
npm run dev
# App opens on http://localhost:5173
```

---

## 👤 Demo Accounts

| Role | Email | Password |
|------|-------|----------|
| 🔴 Admin | admin@safedeal.ai | admin123 |
| 🟢 Buyer | buyer@test.com | test123 |
| 🔵 Seller | seller@test.com | test123 |

---

## 🎯 Demo Flow

1. **Login as Seller** → Add an iPhone product
2. **Login as Buyer** → Browse Marketplace → View iPhone
3. **Start Chat** → Send: `"Scan this QR code to receive payment"`
4. **Watch** → HIGH RISK QR Scam alert appears instantly!
5. **Buy Securely** → Deal created, payment locked 🔐
6. **OTP Displayed** → Share with seller in person
7. **Seller enters OTP** → OTP verified ✅
8. **Buyer confirms** → Payment released 💚
9. **Login as Admin** → See stats, scam alert, and trust score update

---

## 📡 API Documentation

### Auth
| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| POST | /api/auth/register | No | Register new user |
| POST | /api/auth/login | No | Login |
| GET | /api/auth/me | Yes | Get current user |
| PUT | /api/auth/profile | Yes | Update profile |

### Products
| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| GET | /api/products | No | Get all products (filterable) |
| POST | /api/products | Yes | Create product |
| GET | /api/products/:id | No | Get product by ID |
| PUT | /api/products/:id | Yes | Update product |
| DELETE | /api/products/:id | Yes | Delete product |
| GET | /api/products/user/my-products | Yes | Get seller's products |

### Chat
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | /api/chats/send | Send message (with scam check) |
| GET | /api/chats/:productId/:userId | Get chat |
| GET | /api/chats/user/all | Get all user chats |

### AI
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | /api/ai/detect-scam | Detect scam in message |

### Deals
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | /api/deals/create | Create deal |
| GET | /api/deals/my-deals | Get user's deals |
| GET | /api/deals/:id | Get deal by ID |
| POST | /api/deals/:id/lock-payment | Lock payment |
| POST | /api/deals/:id/verify-otp | Verify OTP |
| POST | /api/deals/:id/confirm-delivery | Confirm delivery |
| POST | /api/deals/:id/release-payment | Release payment |
| POST | /api/deals/:id/raise-dispute | Raise dispute / freeze |

### Admin (Admin Only)
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | /api/admin/stats | Platform stats |
| GET | /api/admin/users | All users |
| PUT | /api/admin/users/:id/block | Block/unblock user |
| PUT | /api/admin/users/:id/verify | Verify user |
| GET | /api/admin/deals | All deals |
| PUT | /api/admin/deals/:id/resolve | Resolve deal |
| GET | /api/admin/scam-alerts | All scam alerts |

---

## 🔍 Scam Detection — Supported Types

| Type | Keywords | Risk Level |
|------|----------|-----------|
| QR Scam | qr, scan qr, qr code, receive payment | HIGH |
| OTP Scam | otp, upi pin, pin number, password | HIGH |
| Fake Army | army, military, cisf, parcel, canteen, defense | HIGH |
| Fake Screenshot | payment screenshot, paid screenshot | HIGH |
| Courier Scam | courier charge, delivery charge first, parcel fee | HIGH |
| Advance Payment | advance, token amount, booking amount, pay first | MEDIUM |
| Outside App | whatsapp, telegram, call outside | MEDIUM |

---

## 🔮 Future Scope

- Real-time chat with Socket.io
- Actual Razorpay escrow integration
- Google Maps API for safe meetup locations
- Email/SMS OTP verification
- Product image upload to Cloudinary
- Mobile app with React Native
- AI-powered product price suggestion
- Verified campus marketplace with college email

---

## 🛠 Troubleshooting

| Issue | Solution |
|-------|----------|
| MongoDB connection failed | Check MONGO_URI in server/.env. Whitelist your IP in Atlas. |
| Port 5000 in use | Change PORT in server/.env |
| Client can't reach API | Check VITE_API_URL in client/.env matches backend port |
| npm install fails | Try `npm install --legacy-peer-deps` |
| Blank page on /admin | Login with admin@safedeal.ai, not a regular user |
| Seed fails | Make sure MONGO_URI is correct and Atlas IP is whitelisted |

---

*Built for hackathon demonstration. Not a real financial platform.*
