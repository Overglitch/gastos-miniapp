# gastos-miniapp

Telegram Mini App to review and confirm expenses read from receipt photos before they are saved to a self-hosted Firefly III instance.

- Static page served by GitHub Pages; no secrets in this repository.
- The backend (n8n) verifies Telegram's signed `initData` (Ed25519 third-party validation) and only accepts the owner's Telegram account.
