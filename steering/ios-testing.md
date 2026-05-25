# iOS E2E Testing Guide

## Device Setup

### Starting a Simulator
1. Open Xcode → Window → Devices and Simulators → Simulators tab
2. Or from terminal: `open -a Simulator`
3. Boot a specific device:
   ```bash
   xcrun simctl boot "iPhone 16"
   ```
4. Verify with `mobile_list_available_devices` — device should show `platform: "ios"` and `state: "online"`

### Listing Available Simulators
```bash
xcrun simctl list devices available
```

## Text Input Strategy

### Important: Focus the TextField First
SwiftUI `TextField` on iOS simulators requires a **long press** to reliably gain focus. A regular tap often doesn't activate the keyboard or accept input.

### Recommended Input Flow
```
1. Long press on the text field (500ms) to focus it
2. Use mobile_type_keys to type text
```

Example:
```
mobile_long_press_on_screen_at_coordinates(device, x, y, duration=500)  // Focus field
mobile_type_keys(device, "Hello World", submit=false)
```

### Alternative: Regular tap (less reliable)
`mobile_type_keys` may work after a regular tap on UIKit apps, but SwiftUI TextFields often need the long press approach.

### Submitting Text
To press Return/Done after typing:
```
mobile_type_keys(device, "search query", submit=true)
```

### Clearing Text Fields
1. Triple-tap to select all text
2. Type new text (replaces selection)

Alternative via simctl:
```bash
xcrun simctl io {device_id} input text "Hello"
```

## Navigation

### Back Navigation (No Hardware Back Button)
iOS has no hardware back button. Options:
1. **Tap navigation back button** — Find it via `list_elements_on_screen` (usually top-left)
2. **Swipe from left edge:**
   ```
   mobile_swipe_on_screen(device, direction="right", x=20, y=500)
   ```

### Home Button
```
mobile_press_button(device, "HOME")
```

### Dismissing Keyboard
- Tap outside the text field
- Swipe down on the keyboard area
- Press "Done" or "Return" button on keyboard

## Common iOS Issues

### Issue: Simulator Not Detected
**Symptom:** `list_available_devices` doesn't show iOS devices
**Fix:**
1. Ensure Xcode is installed: `xcode-select --install`
2. Boot simulator: `xcrun simctl boot "iPhone 16"`
3. Open Simulator app: `open -a Simulator`

### Issue: App Not Installed
**Symptom:** `launch_app` fails with app not found
**Fix:** Install the app:
```
mobile_install_app(device, "/path/to/YourApp.app")
```
For simulators, use `.app` directory or `.zip` file.

### Issue: System Alerts Blocking
**Symptom:** iOS permission alerts block the app
**Fix:**
1. Find alert buttons via `list_elements_on_screen`
2. Tap "Allow" or "Don't Allow"
3. Or pre-grant permissions:
   ```bash
   xcrun simctl privacy {device_id} grant all {bundle_id}
   ```

### Issue: Keyboard Not Appearing
**Symptom:** Tapping text field doesn't show keyboard in simulator
**Fix:** Toggle software keyboard:
- In Simulator menu: I/O → Keyboard → Toggle Software Keyboard
- Or shortcut: ⌘+K

### Issue: Dark Mode Affecting Screenshots
**Fix:** Set appearance:
```bash
xcrun simctl ui {device_id} appearance light
```

## iOS-Specific Assertions

Use `mobile_list_elements_on_screen` and search for:
- `text` field for visible text
- `label` field for accessibility labels (`.accessibilityIdentifier()` in SwiftUI)
- `type` field for element type

### Assertion Pattern
```
1. Call mobile_list_elements_on_screen(device)
2. Search results for element with expected text/label
3. If found → PASS, save screenshot with -pass suffix
4. If not found → FAIL, save screenshot with -FAIL suffix immediately
```

## App Lifecycle

### Fresh Start
```
mobile_terminate_app(device, bundleId)
mobile_launch_app(device, bundleId)
```

### Reset App State
```
mobile_uninstall_app(device, bundleId)
mobile_install_app(device, "/path/to/App.app")
mobile_launch_app(device, bundleId)
```

### Background and Foreground
```
mobile_press_button(device, "HOME")      // Background
mobile_launch_app(device, bundleId)       // Foreground again
```

## Screenshot Tips

- iOS simulators include the notch/Dynamic Island in screenshots
- Status bar shows simulated time (not real time)
- Dismiss keyboards before taking screenshots for cleaner captures
- Use platform prefix: `e2e-ios-{test-name}.png`
- For landscape: `mobile_set_orientation(device, "landscape")` first
