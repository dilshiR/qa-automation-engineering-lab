# Framework Troubleshooting

## Issue 001 — Local WebKit Execution Failure

### Environment
- OS: macOS Sonoma 14.6.1
- Playwright: 1.66.0
- Node.js: 24

### Error

`Protocol error (Page.overrideSetting): Unknown setting: PushAPIEnabled`

### Investigation
- Chromium and Firefox tests passed locally.
- WebKit failed during browser page initialization.
- All six sample tests passed in GitHub Actions using the Ubuntu runner.

### Suspected Root Cause
Compatibility between the installed Playwright WebKit version and the local macOS environment.

### Workaround

Execute Chromium and Firefox tests locally:

`npx playwright test --project=chromium --project=firefox`

Execute all three browser projects through GitHub Actions.

### Status
Workaround verified. Exact root cause and permanent local resolution remain pending.