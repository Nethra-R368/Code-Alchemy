🎓 EduCred – Blockchain-Based Certificate Verification (Aptos)

EduCred is a **blockchain-powered certificate issuance and verification system** built using **Aptos Move**, **FastAPI**, and a **lightweight HTML/CSS/JavaScript frontend**.
It ensures that certificates are **tamper-proof, verifiable, and trustless**.

---

## 🚀 Features

* ✅ Issue certificates securely on **Aptos Devnet**
* 🔍 Verify certificates instantly using hash comparison
* 🔐 Prevents certificate tampering & duplication
* 🌐 Simple web-based UI (no wallet needed for demo)
* ⚡ FastAPI backend with Aptos SDK integration

---

## 🧱 Tech Stack

### Frontend

* HTML
* CSS
* JavaScript (Fetch API)
* Runs on a local static server

### Backend

* Python
* FastAPI
* Aptos Python SDK

### Blockchain

* Aptos Blockchain (Devnet)
* Smart Contract written in **Move**

---

## 📁 Project Structure

```
COSMO/
│
├── app/                         # Backend (FastAPI)
│   ├── main.py                  # FastAPI entry point
│   ├── routes/                  # API routes
│   │   └── recommend.py
│   ├── services/                # Business logic
│   │   ├── aptos_service.py     # Aptos blockchain interaction
│   │   ├── blockchain_service.py
│   │   ├── hash_service.py
│   │   ├── ai_services.py
│   │   └── database.py
│   ├── models.py
│   ├── schemas.py
│   └── __init__.py
│
├── frontend/                    # Frontend
│   ├── index.html
│   ├── script.js
│   └── style.css
│
├── sources/                     # Aptos Move smart contract
│   └── certificates.move
│
├── Move.toml                    # Aptos Move config
├── edudb.db                     # Local database (optional)
├── create_db.py                 # DB setup script (optional)
├── tests/
├── venv/
└── README.md
```

---

## 🔗 Smart Contract

* Written in **Move**
* Deployed on **Aptos Devnet**
* Stores **certificate hashes on-chain**
* Ensures immutability and public verification

---

## ⚙️ Setup & Run Instructions

### 1️⃣ Backend Setup

```bash
# Activate virtual environment
source venv/bin/activate  # (Linux/Mac)
venv\Scripts\activate     # (Windows)

# Install dependencies
pip install -r requirements.txt

# Run backend
uvicorn app.main:app --reload
```

Backend runs at:

```
http://127.0.0.1:8000
```

---

### 2️⃣ Frontend Setup

```bash
cd frontend
python -m http.server 5500
```

Open in browser:

```
http://localhost:5500
```

---

## 🧪 API Endpoints

### ➕ Issue Certificate

```
POST /certificates/issue
```

```json
{
  "hash": "POOJA_CERT_001"
}
```

### ✔ Verify Certificate

```
POST /certificates/verify
```

```json
{
  "hash": "POOJA_CERT_001"
}
```

---

