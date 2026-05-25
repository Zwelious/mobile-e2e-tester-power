---
name: "mobile-e2e-tester"
displayName: "Mobile E2E Tester"
description: "Automated end-to-end testing for Android and iOS mobile apps using mobile-mcp. Runs test flows on emulators/simulators and real devices, captures screenshots at every assertion, and generates .docx reports with embedded screenshots."
keywords: ["mobile", "e2e", "testing", "screenshot", "android", "ios", "emulator", "simulator", "automation", "xcuitest", "espresso", "appium"]
author: "Zwelious"
---

# Mobile E2E Tester

## Overview

Mobile E2E Tester is a Kiro Power that automates end-to-end testing on Android emulators/devices and iOS simulators/devices using [mobile-mcp](https://github.com/mobile-next/mobile-mcp). It runs test flows, captures screenshots at every step, and generates a `.docx` report with embedded screenshots — useful for documenting test results, catching regressions, and sharing evidence with teams.

Key capabilities:
- **Cross-platform**: Test on both Android and iOS from a single interface
- **Screenshot capture** on every assertion (pass and fail)
- **Automatic .docx report generation** with embedded screenshots and results table
- **Platform-aware input handling** (ADB for Android, native for iOS)
- **Failure-first documentation** — failures are always screenshotted and highlighted
- **No platform-specific knowledge required** — mobile-mcp abstracts the differences

## Available Steering Files

- **android-testing.md** — Android-specific workflows, ADB tips, emulator setup, and common issues
- **ios-testing.md** — iOS-specific workflows, simulator handling, and gesture navigation
- **report-generation.md** — How to generate and customize the .docx test report

## Onboarding

### Prerequisites

**General:**
- Node.js 18+ (for npx to run mobile-mcp)
- Python 3 with `python-docx` package for report generation: `pip3 install python-docx`

**For Android:**
- Android Studio installed with at least one emulator configured
- `ANDROID_HOME` environment variable set (typically `~/Library/Android/sdk`)
- ADB available (typically at `$ANDROID_HOME/platform-tools/adb`)
- App APK installed on the emulator

**For iOS:**
- Xcode installed with at least one simulator configured
- Simulator booted and running
- App `.app` bundle installed on the simulator

### Quick Start

1. Install the power in Kiro
2. Start an Android emulator or iOS simulator
3. Install your app on the device
4. Trigger the E2E test hook (or ask Kiro to run E2E tests)
5. Review the generated report at `e2e-test-report.docx`

### Verification

Before running tests, verify devices are available:
1. Use `mobile_list_available_devices` to see all online devices
2. Confirm your target device shows `state: "online"`
3. Launch your app with `mobile_launch_app`

## Common Workflows

### Workflow 1: Full E2E Test Run (Single Device)

**Goal:** Run all tests on one device with screenshots at every step.

**Steps:**
1. List available devices → pick target device
2. Launch the app on the device
3. Verify app loaded via `mobile_list_elements_on_screen`
4. Take initial screenshot as baseline
5. For each test case:
   - Perform actions (tap, type, swipe)
   - Assert expected state via element inspection
   - Take screenshot (labeled pass/fail)
6. Generate `.docx` report with all results

### Workflow 2: Cross-Platform Test Run

**Goal:** Run the same test suite on both Android and iOS.

**Steps:**
1. List all available devices (both platforms)
2. Run test suite on Android device first
3. Run same test suite on iOS device
4. Generate combined report comparing results across platforms

### Workflow 3: Failure Documentation

**Goal:** When a test fails, capture maximum evidence.

**Steps:**
1. On assertion failure, immediately take screenshot
2. Log expected vs actual values
3. Capture element tree state via `mobile_list_elements_on_screen`
4. Continue with remaining tests (don't stop)
5. Generate report with failures prominently marked ❌

## Test Execution Protocol

### Before Each Test
1. Ensure app is in a known state (relaunch if needed)
2. Dismiss any system dialogs or overlays

### During Each Test
1. **Act** — Perform the user action
2. **Wait** — Allow UI to update (check elements)
3. **Assert** — Verify expected state exists in element tree
4. **Screenshot** — Always capture current state

### After Each Test
1. Record result (pass/fail) with details
2. Save screenshot with naming convention

### Screenshot Naming Convention
```
e2e-{platform}-{test-number}-{test-name}-{result}.png
```
Examples:
- `e2e-android-01-greeting-flow-pass.png`
- `e2e-ios-03-counter-reset-FAIL.png`

### Screenshot Storage
All screenshots saved to: `{project_root}/e2e-screenshots/`

## Platform-Specific Notes

### Android
- **Text input:** Use ADB for reliable text entry on Compose apps:
  ```bash
  adb -s {device_id} shell input text "{text}"
  ```
- **Keyboard dismiss:** `mobile_press_button` with button="BACK"
- **Stylus overlay fix:** If handwriting overlay appears:
  ```bash
  adb -s {device_id} shell settings put secure stylus_handwriting_enabled 0
  ```
- **ADB path (macOS):** `~/Library/Android/sdk/platform-tools/adb`

### iOS
- **No BACK button** — Use swipe gesture or tap navigation back button
- **Text input:** Use **long press** (500ms) on the TextField to focus it, then `mobile_type_keys` to type. Regular tap often doesn't activate SwiftUI TextFields.
  ```
  mobile_long_press_on_screen_at_coordinates(device, x, y, duration=500)
  mobile_type_keys(device, "text", submit=false)
  ```
- **Home button:** `mobile_press_button` with button="HOME"
- **Keyboard dismiss:** Tap outside the text field or use "Done"/"Return" key
- **Boot simulator (headless):** `xcrun simctl boot "iPhone 16"` — no Simulator.app window needed
- **Enable software keyboard:** Run `osascript` to toggle Cmd+K in Simulator, or set via defaults

## Report Generation

Reports are generated as `.docx` files with:
- Title and metadata (device, date, platform)
- Test results table (test name, expected, actual, status)
- Embedded screenshots (especially failures)
- Findings and observations section

See the **report-generation** steering file for full details.

## Troubleshooting

| Problem | Solution |
|---------|----------|
| No devices found | Start emulator/simulator, verify with `mobile_list_available_devices` |
| Text input not working (Android) | Disable stylus handwriting, use ADB input |
| App not launching | Verify package/bundle ID, ensure app is installed |
| Element not found | Scroll, wait for render, check if keyboard is covering |
| Screenshots blank | Wait for UI update, verify state with `list_elements_on_screen` first |

## Best Practices

- Always start tests from a fresh app state (terminate + relaunch)
- Use `list_elements_on_screen` for assertions, not screenshots
- Take screenshots AFTER assertions, not before
- Name tests descriptively — a failing test name should explain what broke
- Run the same tests on both platforms when possible
- Keep test flows short and focused — one feature per test
- Always capture failure screenshots immediately
- Generate reports even for passing runs — they serve as documentation

## Configuration

No additional configuration required beyond the MCP server. Works with any app installed on an available Android emulator/device or iOS simulator/device.

The `ANDROID_HOME` environment variable should be set to your Android SDK path. On macOS this is typically `~/Library/Android/sdk`.
