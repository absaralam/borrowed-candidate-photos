# borrowed-candidate-photos

Candidate photos that are not theirs

Some remote applicants use borrowed identities. This page covers photo checks as one small step.

This is the static HTML page version of that page. It shows the ai and deepfake detector widget from FaceSeek, so visitors can try the check without leaving.

Prefer not to host anything? https://faceecho.com is a hosted option.

## Get it running

- Open `index.html` in a browser, or serve the folder with `python -m http.server`.
- Set your code: `node tools/set-ref.mjs YOURREFCODE`.

```bash
python -m http.server 8080
```

## The snippet

```html
<script src="https://www.faceseek.online/ai-widget.js" data-ref="YOURCODE"></script>
<p style="font:12px/1.4 sans-serif;text-align:center;margin:6px 0">Powered by <a href="https://www.faceseek.online/ai-image-detector" target="_blank" rel="noopener">FaceSeek</a> — free AI &amp; deepfake detector</p>
```

## Notes

One `index.html` and a stylesheet. The widget snippets are pasted as-is. `tools/set-ref.mjs` swaps your referral code into every file in one go.

- The widget scripts load from faceseek.online, so the page needs internet access.
- A strict Content-Security-Policy has to allow `script-src https://www.faceseek.online`.

Please search only for photos you have the right to use. Some notes on doing that properly are in [docs/NOTES.md](docs/NOTES.md).

---
A working starting point rather than a finished product. MIT licensed.
