
# 🎓 EduCred – Blockchain-Based Certificate Verification System

EduCred is a **blockchain-powered certificate issuance and verification platform** built on **Aptos**, designed to prevent **certificate forgery, tampering, and duplication**.
It enables institutions to issue certificates on-chain and allows anyone to instantly verify authenticity using a simple web interface.

---

## 🚀 Key Features

### 🔐 Blockchain-Powered Security

* Certificates are stored as **hashed records on the Aptos blockchain**
* Once issued, certificates **cannot be altered or deleted**
* Prevents tampering, duplication, and fake certificates

### 🧾 Certificate Issuance

* Institutions can issue certificates by submitting a unique certificate hash
* Each issuance triggers an **on-chain transaction**
* Transparent and verifiable via Aptos Explorer

### ✅ Instant Certificate Verification

* Anyone can verify a certificate using its hash
* Real-time verification against **on-chain data**
* Detects fake or tampered certificates instantly

### 🌐 Decentralized Trust Model

* No reliance on centralized databases
* Blockchain acts as the **single source of truth**
* Publicly verifiable and auditable

### 🧠 Modular Backend Architecture

* Clean separation of:

  * API routes
  * Business logic
  * Blockchain services
  * Hashing utilities
* Easy to extend and maintain

### 🎨 Simple & Deployable Frontend

* Lightweight **HTML + CSS + JavaScript**
* Uses Fetch API to interact with backend
* Can be hosted as a static site (GitHub Pages, Netlify, etc.)

---

## 🏗️ System Architecture (High-Level)

```
Frontend (HTML/CSS/JS)
        |
        | Fetch API (HTTP)
        ↓
FastAPI Backend
        |
        | Aptos SDK
        ↓
Aptos Blockchain (Devnet)
```

---

## 🧑‍💻 Tech Stack

### Frontend

* HTML5
* CSS3
* JavaScript (Vanilla)
* Fetch API
* Static HTTP Server

### Backend

* Python 3
* FastAPI
* Uvicorn
* Pydantic
* REST API Architecture

### Blockchain

* Aptos Blockchain (Devnet)
* Move Language
* Aptos Framework
* Aptos CLI
* Aptos Python SDK

### Database (Optional / Local)

* SQLite (for metadata & future extensions)

---

## 📂 Project Structure

```
COSMO/
│
├── app/                     # Backend (FastAPI)
│   ├── main.py              # App entry point
│   ├── routes/              # API routes
│   │   ├── certificates.py
│   │   └── recommend.py
│   ├── services/            # Business logic
│   │   ├── aptos_service.py
│   │   ├── blockchain_service.py
│   │   ├── hash_service.py
│   │   ├── ai_services.py
│   │   └── database.py
│   ├── models.py
│   ├── schemas.py
│   └── __init__.py
│
├── frontend/                # Frontend (Static)
│   ├── index.html
│   ├── script.js
│   └── style.css
│
├── sources/                 # Aptos Move smart contracts
│   └── certificates.move
│
├── Move.toml                # Aptos Move config
├── edudb.db                 # Local DB (optional)
├── create_db.py
├── tests/
├── venv/
└── README.md
```

---

## 📜 Smart Contract Overview

* Written in **Move**
* Deployed to **Aptos Devnet**
* Stores:

  * Certificate hashes
  * Issuer address
* Enforces:

  * No duplicate certificate entries
  * Immutable certificate records

---

## ▶️ How to Run Locally

### 1️⃣ Backend

```bash
cd COSMO
uvicorn app.main:app --reload
```

Backend runs at:

```
http://127.0.0.1:8000
```

---

### 2️⃣ Frontend

```bash
cd frontend
python -m http.server 5500
```

Frontend runs at:

```
http://localhost:5500
```

---

## 🧪 Example Workflow

1. Institution issues certificate
   → Hash stored on Aptos blockchain

2. User enters certificate hash
   → Backend queries blockchain

3. Verification result returned
   → **Authentic / Fake**

---

## 🔮 Future Enhancements (Planned)

* 🔑 Wallet-based authentication (Petra / Martian)
* 🪪 Role-based access (Issuer vs Verifier)
* 📄 PDF certificate generation with QR codes
* 🧠 AI-based certificate recommendation & analytics
* 🌍 Multi-institution support
* ⛓️ Cross-chain verification support
* ☁️ Cloud deployment (AWS / Vercel)

---

## 🏆 Use Cases

* Universities & Colleges
* Online Certification Platforms
* Hackathons & Competitions
* Skill Verification Platforms
* Recruitment & Background Checks

---

## 🧠 Why EduCred?

> “Trust should be verifiable, not assumed.”

EduCred replaces manual verification and centralized trust with **cryptographic proof on the blockchain**, ensuring transparency, security, and global accessibility.

---


