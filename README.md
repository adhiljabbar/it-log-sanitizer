# 🛡️ IT Log Sanitizer

A lightweight, **100% client-side** web utility that helps IT administrators, developers, and cybersecurity analysts strip sensitive information from logs, configs, and support tickets before sharing them with AI assistants or external teams.

## ✨ Features
- **Zero Server / Total Privacy:** Runs completely in your browser. No data is ever uploaded or logged.
- **One-Click Redaction:**
  - IPv4 Addresses (`[IP_REDACTED]`)
  - Email Addresses (`[EMAIL_REDACTED]`)
  - MAC Addresses (`[MAC_REDACTED]`)
  - API Keys, OpenAI keys, AWS keys, GitHub PATs & JWTs (`[TOKEN_REDACTED]`)
  - Passwords & Secrets (`[SECRET_REDACTED]`)
  - Phone Numbers (`[PHONE_REDACTED]`)
- **Zero Dependencies:** Pure HTML, CSS, and Vanilla JavaScript.

## 🚀 Usage
1. Visit the live GitHub Pages site (or open `index.html` locally in any browser).
2. Paste your raw log or config text.
3. Choose the data types you want to scrub.
4. Click **Sanitize Log** and copy the clean output.

## 🤝 Contributing
Contributions, feature requests, and bug fixes are welcome! Feel free to open an issue or submit a pull request.

## 📄 License
This project is licensed under the MIT License.
