# Web return channels

- **Email.** Separate transactional and marketing mail. Tie content to the user's need and send it when the need arises. Provide a preference center and one-click unsubscribe ([RFC 8058](https://www.rfc-editor.org/rfc/rfc8058)), which large mailbox providers require from bulk senders.
- **Web push.** Ask only after a user gesture and visible value, never on page load. Browsers may quiet or block prompts that users often dismiss. On iPhone and iPad, Safari supports web push only for web apps added to the Home Screen (iOS 16.4 and later).
- **Installation and shortcuts.** Offer PWA installation or a bookmark only after value. For tools, keep cold start fast and remember the last context.
- **Links and search.** Keep URLs stable and deep-linkable into states, so email links, shared links, and search results land where the user expects.
- **Re-entry.** Restore the last view, drafts, filters, and scroll position after a gap or a new device.
- **Consent.** Obtain consent before non-essential tracking where the law requires it, and avoid manipulative consent banners.

Check in a browser with test accounts: permission prompt timing and the state after a decline, email links and unsubscribe flow with a test inbox, empty and end states, and return after a long gap or on another device.
