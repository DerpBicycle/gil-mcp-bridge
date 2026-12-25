---
paths:
  - "src/**/*.ts"
---

# Source rules

- stdout carries JSON-RPC frames only, one per line. Status and error messages go to stderr.
- Relative imports end in `.js`. The compiler accepts them without it, but Node fails at run time.
- A frame with request ids always gets an answer, also when the transport fails.
- The server rotates the refresh token on every use, so concurrent requests share one refresh (`refreshOnce`).
- Keep credential files at mode 0600 and their directory at 0700. Never log a full token.
- Escape server or query values with `escapeHtml` before they reach the OAuth callback page.
