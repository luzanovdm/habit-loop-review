# iOS return channels

- **Notifications.** Ask for permission in context, after the user has seen value. Consider provisional authorization for low-risk cues, which delivers quietly to Notification Center. Use interruption levels honestly: passive for background information, time-sensitive only for events that are genuinely time-bound, and critical only with Apple's entitlement. Group related notifications by thread, respect Focus, and add actions that complete the core action in place. App Review Guideline 4.5.4 forbids requiring notifications to use the app and requires explicit opt-in and an in-app opt-out for promotional notifications ([App Review Guidelines](https://developer.apple.com/app-store/review/guidelines/)).
- **Widgets.** Show the answer to the recurring question. Use interactive widgets (iOS 17 and later) to complete a simple core action without opening the app.
- **Live Activities.** Use only for an event in progress with a defined end.
- **System entry points.** Expose the core action through App Intents for Shortcuts, Siri, Spotlight, and Control Center controls (iOS 18 and later).
- **Apple Watch.** Add complications or Smart Stack widgets when the need is glanceable.
- **Badges.** Count only items that need the user's action, and clear them when handled.
- **Re-entry.** Deep-link every cue to the relevant state, not the home screen. Restore drafts and context after interruption.
- **Privacy.** Tracking across other companies' apps and sites requires App Tracking Transparency permission. Keep product analytics first-party and minimal, and match the privacy label.

Check in one simulator: the permission flow and the state after a decline, notification copy with test data (send test payloads with `xcrun simctl push`), notification actions, widget states, deep links, and behavior after a long gap.
