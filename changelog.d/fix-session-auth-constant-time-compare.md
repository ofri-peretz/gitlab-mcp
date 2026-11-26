### Security

- Remote-auth session credential reuse now compares the cached and incoming token
  with the same constant-time helper the other token checks use.
