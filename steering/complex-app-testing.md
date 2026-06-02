# Testing Complex Apps

## Polling / Wait-for-Element Pattern

NEVER use a single `sleep` then check. Always poll in a loop:

### Protocol: Wait Until Element Appears
```
1. Call mobile_list_elements_on_screen
2. Search results for element with expected text/label/identifier
3. If found → proceed
4. If NOT found → sleep 2, then repeat from step 1
5. Maximum 5 retries (10 seconds total). If still not found → mark as FAIL
```

### Protocol: Wait Until Screen Changes
```
1. Record current screen state (element count or key element)
2. Perform action (tap, type, etc.)
3. Call mobile_list_elements_on_screen
4. Compare to previous state — if different, screen has changed → proceed
5. If same → sleep 2, retry from step 3
6. Maximum 5 retries. If no change → something is wrong
```

### When to Poll
- After tapping a button that triggers navigation
- After submitting a form (waiting for success/error state)
- After launching the app (waiting for main screen to appear)
- After login (waiting for authenticated screen)
- After any network-dependent action (loading states)

---

## Foreground Detection

Before interacting with any element, verify the app is actually in the foreground:

### Check: Am I in the app or on the home screen?
```
1. Call mobile_list_elements_on_screen
2. Look for SpringBoard indicators:
   - Elements with type "Icon" and labels like "Safari", "Messages", "Settings"
   - The search field "dewey-search-field"
3. If SpringBoard elements found → app is NOT in foreground
4. If app-specific elements found (your accessibility identifiers) → app IS in foreground
```

### Fix: Bring app to foreground
```
1. mobile_terminate_app (if stuck)
2. mobile_launch_app
3. Wait 3 seconds
4. Poll list_elements_on_screen until app elements appear (max 5 retries)
```

---

## Text Input (Production Protocol)

### iOS (SwiftUI)
```
1. Long press on the text field (500ms) — this reliably activates focus
2. Wait 500ms for keyboard to appear
3. mobile_type_keys with the text
4. Verify: call list_elements_on_screen and check the TextField's "value" field
5. If value doesn't match → clear and retry:
   a. Long press again to select all
   b. mobile_type_keys with the correct text
```

### iOS (UIKit)
```
1. Tap on the text field (regular tap works for UIKit)
2. mobile_type_keys with the text
3. Verify value in element tree
```

### Android (Jetpack Compose)
```
1. Tap on the text field to focus
2. Disable stylus: adb shell settings put secure stylus_handwriting_enabled 0
3. Use ADB for text input: adb -s {device_id} shell input text "{text}"
4. Dismiss keyboard: mobile_press_button BACK
5. Verify: list_elements_on_screen and check element text/value
```

### Android (XML Views)
```
1. Tap on the text field
2. mobile_type_keys (works for traditional Android Views)
3. Verify value
```

### Clearing Text (Both Platforms)
- iOS: Long press → triple tap to select all → type new text (replaces selection)
- Android: adb shell input keyevent KEYCODE_CTRL_A then KEYCODE_DEL

---

## Element Queries by Accessibility ID

### DO NOT tap by raw coordinates blindly. Use this protocol:

```
1. Call mobile_list_elements_on_screen
2. Find element by "identifier" or "label" or "name" field (NOT coordinates)
3. Extract the element's coordinates from the response
4. Use THOSE coordinates to tap
```

### Why: Coordinates shift between:
- Different device sizes (iPhone 16 vs iPad)
- Orientation changes (portrait vs landscape)
- Dynamic content (lists that grow, banners that appear)
- Keyboard showing/hiding (pushes content up)

### Pattern for finding and tapping:
```
elements = mobile_list_elements_on_screen(device)
target = find element where identifier == "Login Button"
mobile_click_on_screen_at_coordinates(device, target.x, target.y)
```

---

## State Reset Between Tests

### Full Reset (Recommended for independent tests)
```
1. mobile_terminate_app
2. mobile_launch_app
3. Wait for main screen (poll for known element)
```

### Deep Reset (When app state persists between launches)
```
1. mobile_uninstall_app
2. mobile_install_app (from path)
3. mobile_launch_app
4. Wait for onboarding/login screen
```

### Partial Reset (When you need to stay logged in)
```
1. Navigate to a known screen (e.g., home/dashboard)
2. Verify you're on the expected screen
3. Proceed with next test
```

---

## Scrolling & Discovery

### Finding off-screen elements
```
1. Call mobile_list_elements_on_screen
2. If target element not found → swipe up
3. Call mobile_list_elements_on_screen again
4. Repeat up to 5 times
5. If still not found → try swiping down (maybe overshot)
6. If still not found → FAIL, element doesn't exist
```

### Swipe directions:
- Scroll DOWN (reveal content below): swipe direction="up"
- Scroll UP (reveal content above): swipe direction="down"
- Scroll RIGHT (reveal content to right): swipe direction="left"

### Tabbed interfaces:
```
1. List elements to find tab bar buttons
2. Tap the target tab
3. Wait for new content (poll for screen change)
```

---

## Complex Flow Example: Login → Dashboard → Detail

```
Test: "User can log in and view item details"

1. LAUNCH
   - mobile_launch_app
   - Poll until login screen elements appear (email field, password field, login button)
   - Take screenshot: "01-login-screen"

2. LOGIN
   - Long press email field (iOS) / tap (Android)
   - Type email
   - Verify email field value
   - Long press password field / tap
   - Type password
   - Tap "Login" button (find by identifier, use its coordinates)
   - Take screenshot: "02-credentials-entered"

3. WAIT FOR DASHBOARD
   - Poll list_elements_on_screen until dashboard elements appear
   - Look for: navigation bar title, list items, tab bar
   - Maximum 10 retries (20 seconds) — login can be slow
   - Take screenshot: "03-dashboard-loaded"

4. TAP LIST ITEM
   - Find first list item by identifier/label
   - Extract coordinates
   - Tap
   - Poll until detail screen elements appear
   - Take screenshot: "04-detail-screen"

5. ASSERT
   - Verify expected elements exist on detail screen
   - Record pass/fail
   - Take final screenshot
```

---

## Error Recovery

### If the app crashes:
```
1. Detect crash: list_elements_on_screen shows SpringBoard
2. Take screenshot immediately (evidence)
3. Mark current test as FAIL
4. Relaunch app
5. Continue with next test (don't stop the suite)
```

### If an element is not tappable (covered by keyboard):
```
1. Dismiss keyboard: 
   - iOS: tap empty area or press "Done"/"Return"
   - Android: mobile_press_button BACK
2. Verify element is now visible
3. Retry the tap
```

### If navigation goes wrong:
```
1. Take screenshot (evidence of wrong state)
2. Try pressing BACK / swiping back
3. If still wrong → terminate and relaunch
4. Navigate from scratch to the target screen
```

---

## Performance Tips

- Minimize list_elements_on_screen calls — each one takes ~1-2 seconds
- Don't take screenshots for every tiny step — only for assertions and failures
- Batch similar operations (e.g., fill all form fields, then verify all at once)
- Use terminate+relaunch as reset — faster than uninstall+reinstall
