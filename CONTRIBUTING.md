# Contributing

Thanks for helping build the Multi Agent Android app.

- **Never commit secrets** — keys, tokens, keystores, personal URLs.
  Signing passwords come from environment variables only.
- **Regression first:** run unit tests before/after
  (`./gradlew testDebugUnitTest`) and note any pre-existing failure.
- **Native only:** no WebView/Capacitor. Match the web UI exactly; design
  changes need an issue first.
- **Agents stay free:** no rule/guardrail layers on Main or Employees.
- Fork, branch from `main`, focused change, PR with test results and
  phone-width screenshots for visual changes.

Web-side work belongs in
[multi-agent-prototype](https://github.com/ANIMAVE-E/multi-agent-prototype).
