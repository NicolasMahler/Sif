# Sif

An offline notes app. Notes are stored only in the browser that uses it; none are in this repository.

When changing any file, raise `VERSION` in `sw.js` so installed copies update.

With a password on, notes are encrypted with AES-GCM using a key derived by PBKDF2-SHA-256 (600,000 rounds). The password is never stored, so a forgotten one cannot be recovered.
