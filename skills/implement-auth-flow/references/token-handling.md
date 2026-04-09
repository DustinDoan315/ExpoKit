# token handling notes

- Store access/refresh tokens in secure storage when tokens are long-lived.
- Keep in-memory session state as source of truth for rendered auth state.
- Handle token refresh failure by forcing clean logout and route reset.
