# Local QA notes

## Checks completed in a local Chromium browser
- Loaded the page and switched between Korean, Japanese and English. The main name rendered as `남이욱`, `ナム・イウック`, and `Nam Yi Wook`.
- At 1366×768, the intro, profile summary, all three strength cards and their evidence buttons were within the first viewport. Document width equalled viewport width (no horizontal overflow).
- At 1920×1080, the same first-screen content was visible. Document width equalled viewport width (no horizontal overflow).
- Activated an evidence disclosure button with a mouse click, Enter, and Space. All three interaction checks behaved as expected.
- Checked the heading sequence: h1, h2 sections, and h3 cards; no skipped heading levels were found.
- Checked browser console/page errors during the local run: zero JavaScript errors.
- The page contains six external resource links and five in-page navigation links.
- Visible focus styling is defined for links, buttons and the language selector.
- Reduced-motion preference is respected through `prefers-reduced-motion: reduce`.
- External resource links use `target="_blank"` and `rel="noopener noreferrer"`.
- OPIc IM3 is listed without assigning a test language because the language was not confirmed.

## Still requires owner verification after publication
- Open the deployed result URL and the full-hash commit URL in a fresh incognito window without signing in.
- Open each Google Drive/Docs/YouTube link from the published page and confirm the intended public access permissions.
- Run a full contrast audit on all rendered text and backgrounds. Representative muted/body/link/accent colour pairs were checked and exceeded WCAG AA text thresholds, but every state should be verified in the final browser.
- Inspect the final deployed browser Console.
- Search the complete Git history, deployment files and submission for private information and secrets. Revoke/rotate any secret that was ever committed.
- Record the actual GitHub Pages URL and commit-detail URL in `submission.md`.

These checks were performed against the local HTML file, not a published GitHub Pages site. Do not describe the pending publication checks as completed.
