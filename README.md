---

# EduCred 🎓

### Blockchain-Based Certificate Issuance & Verification using Aptos

EduCred is a **full-stack blockchain application** that enables **tamper-proof certificate issuance and instant verification** using the **Aptos blockchain**.
It eliminates fake certificates by storing cryptographic hashes on-chain and validating them through a secure backend API and user-friendly frontend.

---

## 🔥 Key Features

### 🔐 Blockchain Security

* Certificates are **hashed and stored on Aptos Devnet**
* **Immutable & tamper-proof** verification
* Prevents **duplicate issuance**
* Fully decentralized trust layer

### 📜 Certificate Issuance

* Authorized issuer can issue certificates
* Generates unique certificate hashes
* On-chain transaction proof available

### ✅ Certificate Verification

* Anyone can verify certificates instantly
* Detects **tampered or fake certificates**
* Returns clear verification status

### 🌐 Full-Stack Architecture

* Modular backend with service layers
* Decoupled frontend using Fetch API
* Scalable project structure

### 🧠 AI-Ready Architecture (Extensible)

* AI service layer included for:

  * Skill-based recommendations
  * Candidate profiling
  * Future smart hiring integrations

---

## 🧩 Tech Stack

### 🧠 Blockchain

* **Aptos Blockchain (Devnet)**
* **Move Language** for smart contracts
* On-chain resource storage

### ⚙ Backend

* **FastAPI (Python)**
* REST APIs for issuing & verifying certificates
* Modular services:

  * Blockchain interaction
  * Hashing logic
  * Recommendation engine
* JSON-based API responses
* CORS enabled for frontend integration

### 🎨 Frontend

* **HTML + CSS + JavaScript**
* Fetch API for backend communication
* Lightweight static server
* Responsive UI

### 🗄 Database (Optional / Local)

* SQLite (`edudb.db`)
* Can be extended to PostgreSQL / MongoDB

### 🧪 Dev & Tooling

* Python Virtual Environment
* Node.js for frontend tooling
* Git for version control

---

## 📁 Project Structure

```
COSMOHACKS/
│
├── .aptos/                     # Aptos CLI config
│
├── backend/
│   ├── main.py                 # FastAPI entry point
│   ├── server.js               # Node backend helper (optional)
│   ├── aptos.json              # Aptos network config
│   │
│   ├── routes/
│   │   ├── certificates.py     # Certificate APIs
│   │   ├── profiles.py         # User profiles
│   │   └── recommend.py        # Recommendation APIs
│   │
│   ├── services/
│   │   ├── blockchain.py       # Blockchain abstraction
│   │   ├── aptos_service.py    # Aptos interaction
│   │   ├── hashing.py          # Hash generation
│   │   └── recommender.py      # AI/logic layer
│   │
│   ├── models.py               # Data models
│   ├── schemas.py              # API schemas
│   ├── database.py             # SQLite DB
│
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── index.html          # UI
│   │   ├── script.js           # Fetch logic
│   │   └── style.css           # Styling
│   ├── package.json
│   └── vite.config.js
│
├── sources/
│   └── certificates.move       # Aptos Move smart contract
│
├── tests/
│
├── scripts/
│
├── Move.toml                   # Move config
├── edudb.db                    # Local database
├── README.md
└── .gitignore
```

---

## 🚀 How It Works

### 1️⃣ Certificate Issuance

1. Issuer enters certificate details
2. Certificate hash is generated
3. Hash is stored on Aptos blockchain
4. Transaction hash is returned

### 2️⃣ Certificate Verification

1. User enters certificate hash
2. Backend queries on-chain data
3. Verifies existence and integrity
4. Returns **Verified / Not Found**

---

## 🛠 Setup Instructions

### 🔹 Backend

```bash
cd backend
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate
pip install -r requirements.txt
uvicorn main:app --reload
```

Backend runs on:

```
http://127.0.0.1:8000
```

---

### 🔹 Frontend

```bash
cd frontend
npm install
npm run dev
```

OR simple static server:

```bash
python -m http.server 5500
```

Frontend runs on:

```
http://localhost:5500
```

---

### 🔹 Smart Contract

```bash
aptos move compile
aptos move publish
```

Deployed on **Aptos Devnet**.

---

## 🧠 Future Enhancements

* NFT-based certificates
* Role-based issuer permissions
* IPFS storage for certificate PDFs
* DAO-based verification authority
* Zero-knowledge verification
* Employer verification dashboard
* Wallet-based authentication
* Multi-institution onboarding

---

## 🏆 Why EduCred?

✔ Eliminates fake certificates
✔ Blockchain-secured trust
✔ Real-world deployable
✔ Hackathon & production ready
✔ Scalable & extensible

---

