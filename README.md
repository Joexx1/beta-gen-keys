# BETA - Access Code Registry

Public, signed access-code document for the **BETA Steam Account Generator** (client + admin console).

- `codes.json` - HMAC-SHA256 signed code document (`beta_codes` v2), published by the BETA KeyServer whenever the admin console syncs.
- Contains only SHA-256 code hashes, expiry timestamps, revoke flags and one-device binding slots. No plaintext codes, no keys, no personal data.

Do not edit `codes.json` manually - any change breaks the signature and clients fail closed.

DEV BY JOE