# fhg-test

Konami code snippet for MediaWiki — a tiny gadget-style script that listens for the classic Konami code and shows a notification when triggered.

## Files

- `common.js` — the JavaScript listener that works in MediaWiki (uses `mw.notify` when available, with a fallback toast).

## Installation

As a quick test you can load the file from a page or gadget. For production install it as a gadget or ResourceLoader module.

Example (quick test):

```html
<script src="/path/to/common.js"></script>
```

Example (gadget):

1. Go to Special:Preferences -> Gadgets (or your wiki's gadget management)
2. Create a new gadget and paste the contents of `common.js` as `common.js` for the gadget.

## License

This repository is licensed under the Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International (CC BY-NC-SA 4.0). See LICENSE for details.
