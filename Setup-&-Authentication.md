# Setup & Authentication

## First Run

```bash
outpost setup
```

This walks you through:
1. **Optional features** — enable/disable Teams access (requires additional permissions)
2. **Timezone** — set your IANA timezone for calendar events (e.g. `America/New_York`)
3. **Microsoft login** — device code flow authentication

## How Authentication Works

Outpost uses **MSAL device code flow** with a pre-registered multi-tenant Azure AD app. During setup:

1. You're shown a code and a URL (`https://microsoft.com/devicelogin`)
2. Open the URL in any browser, enter the code
3. Sign in with your Microsoft account and consent to the requested permissions
4. Outpost receives a token and stores it securely

### Token Storage

Tokens are cached using OS-level encryption where available:
- **Windows** — DPAPI (Data Protection API)
- **macOS** — Keychain
- **Linux** — libsecret (falls back to file-based cache)

Tokens auto-refresh using refresh tokens, so you rarely need to re-authenticate.

## Re-running Setup

You can re-run `outpost setup` at any time to:
- Enable or disable Teams access
- Change your timezone
- Re-authenticate (e.g. after token expiry or scope changes)

## Checking Auth Status

```bash
outpost auth status
outpost auth status --output json
```

## See Also

- [[Permissions & Scopes]] — which permissions are requested and why
- [[Multi-Account Profiles]] — managing multiple Microsoft accounts
