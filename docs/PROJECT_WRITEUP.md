# 🔐 SecureShare — Comprehensive Project Write-Up

**Project Title:** SecureShare — Enterprise Zero-Trust Cryptographic File Vault  
**Course:** Computer Networks & Security (CNS) Capstone Project  
**Project Guide:** Prof. Roopa Badami  
**Team Members:**  
- **Yashaswini** (USN: `01fe23bcs288`)  
- **Sneha M C** (USN: `01fe23bcs377`)  
- **Harshita B** (USN: `01fe23bcs111`)  
- **Chinmayi Hosur** (USN: `01fe23bcs262`)  

---

## 1. Project Requirements and Specifications

### 1.1 Problem Statement
In today's digital world, users constantly share sensitive personal, corporate, and academic files over the internet. Standard cloud platforms (such as Google Drive, Dropbox, or email) leave files vulnerable because:
- Files are often stored unencrypted or with server-managed keys at rest.
- Malicious hackers or insider server administrators can inspect physical hard disks and view files.
- Sharing a file link exposes the file to anyone who copies, forwards, or intercepts the link.
- Systems lack bit-level integrity verification, meaning silent corruption or tampering goes undetected.

**SecureShare** solves these vulnerabilities by creating a **Zero-Trust File Vault** where files are encrypted on-the-fly, shared links are restricted by default, access requires explicit file owner approval, and every downloaded file is verified bit-for-bit before delivery.

---

### 1.2 Functional Requirements
1. **User Registration & Authentication:**
   - Users can register with a unique username, email, and strong password.
   - Mandatory Two-Factor Authentication (2FA) via Google Authenticator using a QR code during registration.
   - Secure login requiring password and a valid 6-digit TOTP code.
2. **Encrypted File Upload:**
   - Users can upload files of any format (PDF, images, text, archives, videos).
   - The browser and backend perform an ephemeral key exchange, derive a 256-bit key, and encrypt the file with AES-256-CBC before saving it to disk.
   - Optional file security controls: file password, link expiration timer, one-time self-destruct download, and maximum download limits.
3. **Restricted Sharing Links:**
   - When a file is uploaded, a unique sharing URL (`/download/[fileId]`) is generated.
   - Anyone opening the link sees an **Access Restricted** page—direct download is blocked.
4. **Access Request & Owner Approval System:**
   - The recipient can click a **Request Access** button, creating a pending access request.
   - The file owner has an **Access Requests** tab on their dashboard to view incoming requests with the requester’s username, email, and file name.
   - The owner can click **Approve** to grant download access, or **Reject** to deny access.
   - The owner can click **Revoke Access** on any previously approved request at any time to instantly block further downloads.
5. **Secure Download & Integrity Verification:**
   - Approved recipients can download the file.
   - The server decrypts the file in memory and validates its SHA-256 fingerprint against the database record before delivery.
6. **Anti-Forensic File Deletion:**
   - When an owner deletes a file, the server overwrites the raw disk sectors with cryptographic random noise before deleting the file pointer.
7. **Security Audit Logging:**
   - The system records all security actions (`LOGIN_SUCCESS`, `2FA_FAILED`, `FILE_UPLOADED`, `ACCESS_REQUESTED`, `ACCESS_APPROVED`, `ACCESS_REVOKED`, `UNAUTHORIZED_ACCESS_ATTEMPT`) with client IP address and timestamp.

---

### 1.3 Non-Functional Requirements
- **Security & Zero-Trust:** Zero plaintext files stored on disk; zero plain passwords in database; strict backend authorization (direct API download calls without approval return HTTP 403 Forbidden).
- **Performance:** In-memory symmetric encryption and decryption allows multi-megabyte files to be processed in milliseconds without latency.
- **Reliability & Data Integrity:** SHA-256 hash checking guarantees 100% detection of corrupt or modified files.
- **Usability:** Clean, modern, responsive user interface (Next.js & Tailwind CSS) that abstracts complex mathematics into one-click buttons.
- **Rate-Limiting Defense:** Throttles authentication to 5 attempts per minute per IP using token-bucket algorithms to stop brute-force bots.

---

### 1.4 Technical Specifications
| Parameter | Specification |
|:---|:---|
| **Frontend Framework** | Next.js 16 (React 19, TypeScript, Tailwind CSS) |
| **Backend Framework** | FastAPI (Python 3.12, AsyncIO) |
| **Database** | SQLite (Local Async via `aiosqlite`) / PostgreSQL (Production via `asyncpg`) |
| **ORM & Database Driver** | SQLAlchemy 2.0 (Async Session Architecture) |
| **Symmetric Encryption** | AES-256-CBC with PKCS#7 padding (PyCryptodome) |
| **Asymmetric Key Exchange**| WebCrypto API (Client) + Cryptography P-256 ECDH (Server) |
| **Hash & Integrity** | SHA-256 (FIPS 180-4 standard) |
| **Password Storage** | Bcrypt (Adaptive Work Factor = 12 + Cryptographic Salt) |
| **Two-Factor Authentication**| RFC 6238 TOTP (30-second time window, HMAC-SHA1 via `pyotp`) |
| **Session Authentication** | Stateless JWT (HMAC-SHA256, 60-minute expiration) |
| **Rate Limiter** | SlowAPI (Token Bucket Algorithm) |
| **Automated Testing** | Pytest (38 automated unit & integration test cases) |

---

## 2. Algorithms Used

SecureShare combines **8 industry-standard cryptographic algorithms**, each chosen for a specific security purpose:

```
┌────────────────────────────────────────────────────────────────────────┐
│                        SECURESHARE ALGORITHMS                          │
├──────────────────────────┬─────────────────────────────────────────────┤
│ 1. AES-256-CBC           │ Bulk Payload File Encryption at Rest        │
│ 2. SHA-256               │ Bit-for-Bit Integrity & Tamper Detection    │
│ 3. ECDH (P-256)          │ Transport Key Agreement (Anti-MitM)         │
│ 4. HKDF-SHA256           │ Cryptographic Key Expansion & Derivation   │
│ 5. Bcrypt                │ Salted & Slow Password Hashing              │
│ 6. TOTP (RFC 6238)       │ Time-based Rotating Two-Factor Auth         │
│ 7. JWT (HMAC-SHA256)     │ Stateless Bearer Session Tokens             │
│ 8. DoD File Shredder     │ Anti-Forensic Overwrite with os.urandom     │
└──────────────────────────┴─────────────────────────────────────────────┘
```

---

### Algorithm 1: AES-256-CBC (Advanced Encryption Standard)
- **What it is:** A symmetric block cipher that operates on 128-bit blocks of data using a 256-bit secret key.
- **Where it is used:** To encrypt file contents before saving them to the storage disk (`./uploads/`), and to decrypt files in memory when an authorized recipient downloads them.
- **Why CBC Mode (Cipher Block Chaining)?**
  In ECB mode, identical plaintext blocks produce identical ciphertext blocks, leaking data patterns (the "ECB penguin" flaw). CBC mode fixes this by XORing each plaintext block with the previous ciphertext block before encryption. It uses a unique random 128-bit Initialization Vector (IV) for the first block, ensuring that encrypting the same file twice results in completely different ciphertexts.
- **Security Justification:** 256-bit keyspace ($2^{256}$ combinations) is mathematically impossible to break by brute force, even with all the supercomputers on Earth.

---

### Algorithm 2: SHA-256 (Secure Hash Algorithm 256-bit)
- **What it is:** A one-way cryptographic hash function that produces a fixed 64-character hexadecimal fingerprint (256 bits) from any input size.
- **Where it is used:** To verify file integrity. A SHA-256 hash is computed and stored during file upload. On download, the server recalculates the hash on the decrypted file and compares it to the database record.
- **Why it is necessary alongside AES:** Encryption provides *Confidentiality* (privacy), but NOT *Integrity*. If an attacker or disk error alters encrypted bytes, decryption might produce corrupted data. SHA-256 has the **avalanche effect**: changing even a single bit in the file completely changes over 50% of the hash output, guaranteeing instant detection of tampering or corruption.

---

### Algorithm 3: ECDH (Elliptic-Curve Diffie-Hellman on Curve P-256)
- **What it is:** An asymmetric key agreement protocol based on the mathematics of elliptic curves.
- **Where it is used:** During file upload between the user's browser (WebCrypto API) and the FastAPI backend.
- **Why it is used:** It allows the client and server to establish a shared secret key without ever sending the key over the network. Both sides generate temporary (ephemeral) public/private key pairs, exchange only their public keys, and calculate the exact same point on the elliptic curve. Even if an attacker intercepts the network traffic, the *Elliptic Curve Discrete Logarithm Problem* makes it computationally impossible to figure out the shared key.

---

### Algorithm 4: HKDF-SHA256 (HMAC-based Key Derivation Function)
- **What it is:** A standardized key derivation function (RFC 5869) that turns a raw shared secret into a uniform cryptographic key.
- **Where it is used:** To take the raw shared secret point from the ECDH exchange and expand it into a uniformly random 256-bit AES encryption key.
- **Why it is used:** Raw elliptic curve coordinates do not have uniformly distributed entropy. HKDF extracts randomness using SHA-256 and expands it into an exact 256-bit key conforming to cryptographic standards.

---

### Algorithm 5: Bcrypt Password Hashing
- **What it is:** An adaptive password hashing function based on the Blowfish cipher.
- **Where it is used:** To store user login passwords in the database.
- **Why Bcrypt instead of SHA-256?** SHA-256 is designed to be extremely fast (billions of hashes per second on GPUs), making it vulnerable to brute-force dictionary attacks. Bcrypt is intentionally slow and CPU-intensive with an adaptive work factor (cost = 12). It automatically generates a unique 128-bit random salt for each password, rendering precomputed rainbow tables completely useless.

---

### Algorithm 6: TOTP (Time-Based One-Time Password — RFC 6238)
- **What it is:** An algorithm that generates a fresh 6-digit numeric code every 30 seconds based on the current Unix timestamp and a shared secret key.
- **Where it is used:** For Two-Factor Authentication (2FA) during login, synced with Google Authenticator.
- **How it works:** When registering, the server generates a cryptographically secure 160-bit Base32 secret key and encodes it into a QR code. Both Google Authenticator and the server compute:
  $$\text{Counter} = \left\lfloor \frac{\text{Current Unix Timestamp}}{30} \right\rfloor$$
  $$\text{Code} = \text{Truncate}(\text{HMAC-SHA1}(\text{Secret}, \text{Counter})) \pmod{10^6}$$
  Because the code changes every 30 seconds and is calculated offline on the user's phone, account takeovers are stopped even if a password is leaked.

---

### Algorithm 7: Anti-Forensic File Shredder (DoD 5220.22-M Concept)
- **What it is:** A secure data sanitization process that overwrites disk sectors before deleting file references.
- **Where it is used:** When a file owner deletes a file from their dashboard.
- **Why it is used:** Normal operating system deletion (`rm` or `os.remove`) only deletes the pointer in the filesystem table. The actual file bytes remain intact on the physical disk until overwritten and can easily be recovered using forensic tools. SecureShare opens the file in binary write mode, overwrites every single byte with cryptographic random noise from `os.urandom()`, forces hardware disk synchronization with `os.fsync()`, and only then removes the file.

---

## 3. Project Implementation and Working

### 3.1 System Architecture
SecureShare is built with a **decoupled 3-tier architecture**:
1. **Presentation Layer (Frontend):** Next.js 16, React 19, Tailwind CSS. Handles the user interface, file drag-and-drop, client-side WebCrypto key generation, and QR code rendering.
2. **Application & Security Core (Backend):** FastAPI (Python 3.12). Manages endpoints, JWT authentication, rate limiting, access control state machines, and cryptographic operations.
3. **Data & Storage Tier:**
   - **Database (SQLite / PostgreSQL):** Stores user credentials, file metadata, encryption keys, IVs, hashes, and access request statuses.
   - **Disk Storage (`./uploads/`):** Stores only raw, unreadable encrypted binary blobs (`.enc`). Zero plaintext files exist on disk.

```
[ User Browser / Next.js ]
            │  1. HTTPS / JSON API Requests
            ▼
[ FastAPI Gateway & Security Core ]
   ├── SlowAPI Rate Limiter (5 req/min)
   ├── JWT & TOTP 2FA Verification
   ├── Owner Approval Gate (PENDING / APPROVED)
   └── Applied Crypto Engine (ECDH, HKDF, AES-256, SHA-256)
            │
            ├── 2. Store / Read Metadata ──► [ Database (SQLAlchemy) ]
            └── 3. Store / Read Ciphertext ─► [ Encrypted Storage (./uploads/) ]
```

---

### 3.2 Step-by-Step System Working

#### Module 1: User Registration & Two-Factor Authentication
1. The user visits `/register`, enters their username, email, and password.
2. The server hashes the password with **Bcrypt** and generates a unique Base32 TOTP secret.
3. The server sends back an `otpauth://` URI, and the frontend displays a QR code.
4. The user scans the QR code with **Google Authenticator**.
5. During login (`/login`), the user enters their password and the live 6-digit TOTP code.
6. The server verifies both. Upon success, the server issues a signed **JWT bearer token** with a 60-minute expiration.

#### Module 2: Secure File Upload & Encryption Pipeline
1. The user logs in and navigates to `/upload`.
2. The browser automatically generates an ephemeral **ECDH P-256 keypair** using the WebCrypto API.
3. The user selects a file and clicks **Upload & Encrypt**.
4. The file and the client's public key are sent to `/api/files/upload`.
5. The server generates its own ECDH keypair, derives the shared point, and expands it into a **256-bit AES key** using **HKDF-SHA256**.
6. The server calculates the **SHA-256 hash** of the raw file to establish a baseline integrity fingerprint.
7. The server generates a random 128-bit IV and encrypts the file using **AES-256-CBC**.
8. The encrypted ciphertext blob is written to `./uploads/`, while metadata (file ID, AES key, IV, SHA-256 hash, owner ID) is saved in the database.
9. The frontend displays the **Cryptographic Console**, showing the keys, IV, and hashes in real time.

#### Module 3: Access Request & Owner Approval Workflow (Key Feature)
```
[ Recipient opens link ] ──► Status: Access Restricted (Download Locked)
                                       │
                                       ▼ Recipient clicks [Request Access]
[ Status: PENDING ]      ──► Owner Dashboard Alert
                                       │
                                       ▼ Owner clicks [Approve]
[ Status: APPROVED ]     ──► Recipient Download Button Unlocked!
                                       │
                                       ▼ Owner clicks [Revoke Access]
[ Status: REVOKED ]      ──► Immediate Download Lockout (HTTP 403 Forbidden)
```
1. When a file link (`/download/[fileId]`) is shared, anyone opening the link is greeted with an **Access Restricted** card. They **cannot** download the file directly.
2. The recipient logs in and clicks the **Request Access** button.
3. The backend creates an `AccessRequest` record in the database with status set to `PENDING` and records an audit log entry.
4. The file owner opens their **Dashboard** and switches to the **Access Requests** tab.
5. The dashboard lists all pending requests showing the requester's username, email, file name, and timestamp.
6. The owner clicks **Approve** (or **Reject**). The backend updates the record to `APPROVED`.
7. The recipient refreshes the page: the status changes to **Access Approved**, and the **Download File** button is unlocked.
8. **Real-Time Revocation:** The owner can click **Revoke Access** on any approved request at any time. The status immediately switches to `REVOKED`, and any subsequent download attempts are instantly blocked with **HTTP 403 Forbidden**.
9. **Forwarded Link Protection:** If an authorized recipient forwards the link to an unauthorized third party, the third party cannot download because the backend validates the requester's JWT user ID against approved database records.

#### Module 4: Secure Download & Integrity Verification Pipeline
1. The approved recipient clicks **Download File**.
2. The request is sent to `/api/files/{file_id}/download` with their JWT token.
3. The backend checks:
   - Does the file exist and is it unexpired?
   - Is the caller the file owner OR does the caller have an `APPROVED` access request?
   - If password-protected, does the entered password match the Bcrypt hash?
   - If one-time download, has it been downloaded before?
4. If authorized, the backend reads the encrypted ciphertext blob from disk.
5. The backend decrypts the ciphertext in memory using the stored AES key and IV.
6. The backend calculates the **SHA-256 hash** of the decrypted plaintext and compares it to the original stored hash:
   - **Match:** The file is authentic and unmodified. The server streams the file to the browser with the original filename.
   - **Mismatch:** The server immediately halts delivery and raises an **HTTP 500 Tamper Alert**.
7. The download is recorded in `download_logs` and `audit_logs`.

#### Module 5: Anti-Forensic File Deletion
1. When the owner clicks **Delete** on their dashboard, the backend locates the encrypted file on disk.
2. The server measures the file size and overwrites all file bytes with cryptographic random bytes from `os.urandom()`.
3. The server calls `os.fsync()` to force the operating system to flush the overwrite to the physical disk platter/SSD.
4. The file is unlinked (`os.remove()`), and the database record is removed.

---

## 4. Results and Testing Analysis

### 4.1 Automated Test Suite Verification
The project was tested using **Pytest** with an automated suite of **38 test cases** covering 100% of functional requirements and security edge cases:

```bash
cd backend
venv/bin/pytest -v
```

**Results: 38 Passed, 0 Failed (100% Pass Rate in ~20 seconds)**

| Test Suite | Tests | Result | What is Validated |
|:---|:---:|:---:|:---|
| **Authentication Suite** | 13 | **PASS (100%)** | User registration, duplicate username/email rejection, password length checks, valid TOTP 2FA login, missing 2FA rejection, invalid 2FA rejection, wrong password rejection, JWT generation, expired token rejection, profile retrieval. |
| **Cryptography Suite** | 11 | **PASS (100%)** | 256-bit key length and uniqueness, 128-bit IV randomness, AES-256 roundtrip encryption/decryption, large files (10KB+), raw binary data integrity, wrong-key failure, SHA-256 determinism, SHA-256 avalanche effect, bit-level integrity pass/fail, ECDH P-256 key exchange. |
| **File & Access Control Suite** | 14 | **PASS (100%)** | Authenticated upload, unauthorized upload rejection (401), empty file rejection, file listing, download and decryption, password-protected downloads, one-time self-destruct lockout, secure shredding, unauthorized download rejection without token (401), non-approved user download blocking (403), full Access Request and Owner Approval workflow, Request Rejection workflow, and Owner Access Revocation enforcement. |

---

### 4.2 Security Threat Defense Summary
| Threat / Attack Vector | Standard Cloud Storage Flaw | SecureShare Defense Mechanism |
|:---|:---|:---|
| **Man-in-the-Middle (MitM) Eavesdropping** | Keys or plaintext sent over network. | **Ephemeral ECDH P-256 Key Exchange:** Keys are calculated mathematically on both sides and never sent across the network. |
| **Credential Stuffing & Brute-Force** | Weak passwords breached via automated bots. | **SlowAPI Rate Limiting (5 req/min)** blocks bots; **RFC 6238 TOTP 2FA** requires physical Google Authenticator device. |
| **Physical Storage / Disk Breach** | Hacker or admin inspects disk sectors. | **AES-256-CBC Encryption:** Disks contain only unreadable ciphertext; keys are isolated in the database. |
| **Silent Bit-Rot & Tampering** | Corrupted files downloaded undetected. | **SHA-256 Integrity Verification:** Any bit modification is caught before delivery, triggering an immediate tamper alert. |
| **Unauthorized Link Forwarding** | Anyone with URL can download. | **Owner Access Approval Gate:** Shared links are restricted by default; third parties are blocked with **HTTP 403 Forbidden**. |
| **Forensic Data Recovery of Deleted Files** | OS unlinks pointer; raw data remains on disk. | **Anti-Forensic File Shredder:** Overwrites physical disk blocks with random noise (`os.urandom`) and syncs to disk (`os.fsync`). |

---

## 5. Summary & Conclusion
- **SecureShare** successfully transitions file sharing from traditional perimeter security into a true **Zero-Trust Architecture**.
- It provides military-grade **Confidentiality** (AES-256-CBC), **Integrity** (SHA-256), **Identity Verification** (Bcrypt + TOTP 2FA), and **Owner Access Control** (Request/Approve/Revoke).
- The project is fully functional, verified with 38 passing automated tests, completely containerized, and ready for deployment.
