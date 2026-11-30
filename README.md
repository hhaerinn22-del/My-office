# Haerin Office

Encrypted personal dashboard for iPhone home screen.

- `index.html` — the app. It holds only an AES-256-GCM ciphertext (PBKDF2-HMAC-SHA256,
  250,000 iterations); the browser decrypts it locally after the passphrase is entered.
- `assets/` — character artwork, avatars and the 180×180 home screen icon.

Nothing readable about the content lives in this repository.
This repository is public, so please do not add plaintext notes here.
