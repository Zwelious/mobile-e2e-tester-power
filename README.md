# Mobile E2E Tester — Kiro Power

Automated end-to-end testing for Android and iOS mobile apps using [mobile-mcp](https://github.com/mobile-next/mobile-mcp).

## What It Does

- Runs E2E test flows on Android emulators/devices and iOS simulators/devices
- Captures screenshots at every assertion (pass and fail)
- Generates `.docx` reports with embedded screenshots and results table
- Works cross-platform from a single interface — no platform-specific knowledge needed

## Install in Kiro

1. Open Kiro → Powers panel → **"Add power from GitHub"**
2. Enter: `https://github.com/Zwelious/mobile-e2e-tester-power`
3. Click Install

Or clone and install from local path:
```bash
git clone https://github.com/Zwelious/mobile-e2e-tester-power.git
```
Then: Powers panel → **"Add power from Local Path"** → select the cloned folder.

## Prerequisites

- **Node.js 18+** (for mobile-mcp)
- **Android:** Android Studio + emulator + `ANDROID_HOME` set
- **iOS:** Xcode + simulator (`xcrun simctl boot "iPhone 16"`)
- **Reports:** `pip3 install python-docx`

## Usage

Once installed, just ask Kiro:
> "Run E2E tests on my app"

Or set up a [user-triggered hook](https://kiro.dev/docs/hooks/) for one-click execution.

## Key Tips

- **Android text input:** Use ADB (`adb shell input text`) — Compose TextFields don't respond to direct typing
- **iOS text input:** Long press (500ms) on TextField to focus, then `mobile_type_keys` works
- **Headless iOS:** `xcrun simctl boot "iPhone 16"` — no Simulator window needed

## Structure

```
├── POWER.md              # Power metadata + documentation
├── mcp.json              # MCP server config (@mobilenext/mobile-mcp)
└── steering/
    ├── android-testing.md    # Android-specific workflows
    ├── ios-testing.md        # iOS-specific workflows
    └── report-generation.md  # .docx report generation guide
```

## License

MIT
