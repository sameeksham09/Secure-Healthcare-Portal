
# 🔐 Secure Healthcare Portal

A full-stack **Node.js** web application for secure healthcare document sharing with built-in **cryptographic file integrity verification**, role-based access, and real-time email alerts. Built with security-first principles to protect sensitive patient data end-to-end.

---

## 🚀 Features

| Feature | Details |
|---|---|
| **Secure Authentication** | User login/registration with `bcrypt` password hashing (salt rounds: 10) |
| **File Integrity Verification** | SHA-256 cryptographic hashing on every upload and access — detects tampering instantly |
| **Secure File Storage** | Healthcare documents stored via MongoDB GridFS — no plaintext disk exposure |
| **Session Management** | Persistent sessions with `express-session` + flash messaging |
| **Email Notifications** | Automated alerts via `Nodemailer` when files are shared or accessed |
| **File Compression** | ZIP support using `adm-zip` and `archiver` |
| **Tamper Detection** | Hash mismatch triggers immediate ⚠️ warning to user and logs the event |

---

## 🛡️ How File Integrity Works

This is the core security mechanism of the portal:

```
File Upload
    │
    ▼
Generate SHA-256 Hash ──► Store hash in MongoDB alongside file metadata
    │
    ▼
File Access Request
    │
    ▼
Re-compute SHA-256 Hash from stored file
    │
    ▼
Compare with stored hash
    │
    ├── ✅ Match  → File served to user (Intact)
    └── ⚠️ Mismatch → Access blocked + tamper alert triggered
```

Every file access recomputes the hash in real time. Any modification to the file — even a single byte — will produce a different hash and immediately flag the document as compromised.

---

## 🧰 Tech Stack

| Layer | Technology |
|---|---|
| Backend | Node.js, Express.js |
| Database | MongoDB, Mongoose |
| File Storage | MongoDB GridFS (`multer-gridfs-storage`) |
| Templating | EJS |
| Authentication | bcrypt, express-session |
| File Integrity | Node.js `crypto` module (SHA-256) |
| Email | Nodemailer |
| File Compression | adm-zip, archiver |
| Dev Tools | Nodemon, dotenv |

---

## 📁 Project Structure

```
Secure-Healthcare-Portal/
├── src/
│   ├── routes/          # Express route handlers
│   ├── models/          # Mongoose schemas (User, File, Hash)
│   └── middleware/      # Auth guards, session checks
├── views/               # EJS templates
├── public/              # Static assets (CSS, client JS)
├── .env.example         # Environment variable template
├── package.json
└── README.md
```

---

## ⚙️ Getting Started

### Prerequisites

- Node.js v18+
- MongoDB (local or Atlas)
- A Gmail account (or SMTP provider) for Nodemailer

### Installation

```bash
# 1. Clone the repository
git clone https://github.com/sameeksham09/Secure-Healthcare-Portal.git
cd Secure-Healthcare-Portal

# 2. Install dependencies
npm install

# 3. Set up environment variables
cp .env.example .env
# Fill in your MongoDB URI, session secret, and email credentials

# 4. Start the development server
npm run dev
```

### Environment Variables

Create a `.env` file in the root directory:

```env
PORT=3000
MONGODB_URI=mongodb://localhost:27017/healthcare-portal
SESSION_SECRET=your_strong_secret_here
EMAIL_USER=your_email@gmail.com
EMAIL_PASS=your_app_password
```

---

## 🔒 Security Design Decisions

**Why SHA-256?**
SHA-256 is a one-way cryptographic hash function that produces a unique 256-bit fingerprint for any file. It is computationally infeasible to produce two different files with the same hash, making it reliable for tamper detection in healthcare data pipelines.

**Why bcrypt for passwords?**
bcrypt is purpose-built for password hashing — it's intentionally slow and incorporates a salt to defeat rainbow table attacks. Unlike MD5 or SHA-1, bcrypt's cost factor can be increased as hardware improves.

**Why MongoDB GridFS for file storage?**
GridFS stores files as chunks in MongoDB rather than on the local filesystem, avoiding common path-traversal vulnerabilities and making files accessible only through authenticated application logic.

## 🗺️ Roadmap

- [ ] Add AES-256 encryption for files at rest
- [ ] Role-based access control (Admin / Doctor / Patient)
- [ ] Audit log for all file access events
- [ ] HIPAA compliance checklist documentation
- [ ] Docker containerization + CI/CD pipeline

---

## 📄 License

This project is licensed under the MIT License.
