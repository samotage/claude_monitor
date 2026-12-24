---
name: Start Chrome Debug
description: Launch Chrome with CDP debugging port for agent-browser connection
category: Util
tags: [browser, debug, cdp]
---

Start Chrome for Testing, headless, with remote debugging enabled on port 9222 and a separate profile.  Do not start `/Applications/Google Chrome.app` for automation: a second copy carries the bundle ID of Sam's Chrome, so a Dock click activates that copy and Sam cannot open Chrome.

**Run this command:**

```bash
CFT="$HOME/.cache/puppeteer/chrome/mac_arm-158.0.8127.88/chrome-mac-arm64/Google Chrome for Testing.app/Contents/MacOS/Google Chrome for Testing"

"$CFT" --headless=new --use-mock-keychain \
  --remote-debugging-port=9222 \
  --user-data-dir=/tmp/chrome-debug-profile &
```

**Notes:**
- Chrome for Testing has its own bundle ID (`com.google.chrome.for.testing`), so Sam's Chrome and its Dock icon are unaffected
- `--headless=new` opens no window, and `--use-mock-keychain` stops the keychain password prompt.  Keep both flags
- If the path does not exist, the Puppeteer cache was cleaned.  Report it.  Do not use the installed Chrome instead
- Use `/otl/util/connect-agent-browser` to connect agent-browser
- This debug instance won't have your logged-in sessions (it's a fresh profile)
- The profile persists in `/tmp/chrome-debug-profile` until system restart
