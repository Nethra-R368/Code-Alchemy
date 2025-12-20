# Code-Alchemy
EduCred – Blockchain-Based Certificate Verification (Aptos)

EduCred is a blockchain-backed certificate issuing and verification system built on the Aptos blockchain.
It allows institutions to issue tamper-proof certificates and anyone to instantly verify their authenticity.

🧠 Problem Statement

Fake certificates are easy to generate and difficult to verify.
Traditional verification systems are centralized, slow, and unreliable.

✅ Solution

EduCred stores certificate hashes on the Aptos blockchain, making them:

Immutable

Publicly verifiable

Tamper-proof

Any modification to a certificate hash will fail verification immediately.

🏗️ Tech Stack
Blockchain

Aptos

Move language

Devnet deployment

Backend

FastAPI (Python)

aptos-sdk

REST API layer

Frontend

HTML + CSS + JavaScript

Fetch API

Runs on local static server

📂 Project Structure
COSMO/
│
├── app/                     # Backend (FastAPI)
│   ├── main.py               # FastAPI app entry
│   ├── routes/               # API routes
│   │   └── recommend.py
│   ├── services/             # Business logic
│   │   ├── aptos_service.py  # Aptos blockchain interaction
│   │   ├── blockchain_service.py
│   │   ├── hash_service.py
│   │   └── ai_services.py
│   ├── database.py
│   ├── models.py
│   ├── schemas.py
│   └── __init__.py
│
├── frontend/                 # Frontend
│   ├── index.html
│   ├── script.js
│   └── style.css
│
├── sources/                  # Aptos Move smart contract
│   └── certificates.move
│
├── Move.toml                 # Aptos Move config
├── edudb.db                  # Local DB (optional)
├── create_db.py
├── tests/
├── venv/
└── README.md


🔗 Smart Contract

Written in Move

Deployed to Aptos Devnet

Stores certificate hashes on-chain

Prevents tampering & duplication

Location:

sources/certificates.move

🧠 How It Works
1. Issue Certificate

User enters a certificate hash (e.g. POOJA_CERT_001)

Backend submits a transaction to Aptos

Hash is stored immutably on-chain

2. Verify Certificate

User enters certificate hash

Backend reads on-chain data

If hash exists → ✅ Valid

If not → ❌ Fake / Tampered
