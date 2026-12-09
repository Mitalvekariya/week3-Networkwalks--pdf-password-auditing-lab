# 🔐 Week 3 Lab: PDF Password Auditing & Hash Recovery

## 📌 Overview
This project covers **Week 3 Project Modules (W3-PM1 & W3-PM2)** from the Networkwalks Cybersecurity & Ethical Hacking program. The objective was to understand how cryptographic hashes work in password-protected documents and perform controlled password auditing using two different toolsets.

---

## 💡 Core Concept: Hashing vs. Encryption
Understanding the difference between hashing and encryption is fundamental to password auditing:

| Feature | Hashing | Encryption |
| :--- | :--- | :--- |
| **Direction** | **One-Way** (Irreversible) | **Two-Way** (Reversible with a key) |
| **Purpose** | Verifying data integrity & securely storing passwords | Protecting data confidentiality during storage or transit |
| **Output** | Fixed-length unique digest (e.g., `$pdf$...`, SHA-256) | Ciphertext that can be decrypted back to plain text |

---

## 🛠️ Tools & Environment
- **OS:** Windows
- **CLI/GUI Auditing Tool:** John the Ripper (`john-1.9.0-jumbo-1-win64`) + Johnny GUI
- **Web-Based Tools:** Networkwalks Hash Calculator & Password Cracker
- **Wordlist Used:** `JTR_default_password.txt` (3,556 words)

---

## ⚙️ Step-by-Step Methodology

### Method 1: Auditing with John the Ripper (Johnny GUI)
1. **Tool Configuration:** Extracted John the Ripper (Jumbo) and linked `john.exe` inside Johnny's **Settings** menu.
2. **Hash Extraction:** Extracted the `$pdf$` cryptographic hash from `My Locked PDF1.pdf` and saved it cleanly in a `.txt` file.
3. **Dictionary Audit:** Loaded the hash file into Johnny and ran a dictionary attack, recovering the password (`good-luck`).

### Method 2: Auditing with Networkwalks Browser Tools
1. **Hash Generation:** Uploaded `My Locked PDF1.pdf` to the **PDF** tab in the Networkwalks Hash Calculator to extract the `$pdf$` hash string.
2. **Wordlist Testing:** Pasted the hash into the Networkwalks Password Cracker, uploaded the custom `JTR_default_password.txt` wordlist (3,556 words), and executed the audit.
3. **Verification:** Unlocked the PDF using the recovered password to verify access and retrieve the completion flag: `nw{cybersecurity_flag_captured_2608}`.

---

## 📸 Lab Proof & Screenshots
*(Upload your 3 screenshots to this repository and replace the filenames below with your exact uploaded image names)*
- **Flag Captured:** `flag-captured.png`
- **Johnny GUI Audit:** `johnny-result.png`
- **Networkwalks Password Cracker:** `nw-cracker-result.png`

---

## 🛡️ Security Takeaways & Mitigation
- **Enforce Strong Password Policies:** Common dictionary words can be audited in seconds; passwords should use 12+ characters with mixed uppercase, lowercase, numbers, and symbols.
- **Defense in Depth:** Sensitive documents should be protected with multi-factor authentication (MFA), encrypted containers, and strict access permissions rather than weak file passwords alone.

> ⚠️ *Disclaimer: All testing was performed strictly on authorized lab files provided for educational purposes.*
