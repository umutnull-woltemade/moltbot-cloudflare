### What changed

Describe the change in one or two sentences.

### Why

Explain why this change was needed and any design trade-offs.

### Cloudflare Notes

- Target branch for this PR should be `dev` (staging) unless it's a hotfix.
- Ensure no secrets are committed; use Pages/Worker secrets for credentials.
- Confirm that Worker/Edge code uses Web/Workers APIs only (no Node builtins).

### Testing / Verification

- Describe how to verify on the preview URL (what to check).

### Checklist
- [ ] No hardcoded secrets
- [ ] CI checks pass
- [ ] PR targets `dev`
- [ ] Small, focused changes
