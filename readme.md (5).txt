# Password Security & Hashing Project

## 📌 Overview

This project demonstrates the basics of **password security** using **cryptographic hashing**. It shows how passwords are converted into fixed-length hashes using the **SHA-256** algorithm and why storing plaintext passwords is insecure.

All activities were performed in a **local lab environment** for educational purposes only.

---

## 🎯 Objectives

* Understand how password hashing works
* Demonstrate deterministic hashing (same input → same hash)
* Highlight the risks of weak passwords
* Explain why strong passwords improve security

---

## 🛠 Tools Used

* Kali Linux
* Linux Terminal
* SHA-256 (`sha256sum`)

---

## 🧪 Steps Performed

### 1️⃣ Hashing a Weak Password

```bash
echo "12345" | sha256sum
```

### 2️⃣ Hashing a Strong Password

```bash
echo 'P@ssw0rd!2026' | sha256sum
```

### 3️⃣ Demonstrating Deterministic Hashing

Hashing the **same password again** produces the **same hash output**, proving that cryptographic hashes are deterministic.

---

## 🔍 Key Observations

* The same password always generates the same hash
* Weak passwords are easier to target using pre-computed attacks
* Strong passwords significantly improve security
* Hashing protects passwords even if a database is compromised

---

## 📁 Project Contents

* `README.md` – Project explanation
* `report.txt` – Summary of findings
* `video/` – Screen recording demonstrating hashing process

---

## 🚀 Learning Outcome

This project builds a strong foundation in **defensive security** and password protection, which is a critical concept in real-world cyber security systems.

---

## ⚠️ Disclaimer

This project is strictly for **educational purposes**. No real user credentials were used.

---

