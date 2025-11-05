[README.md](https://github.com/user-attachments/files/23373225/README.md)
# Writing Coach

A single‑page web app that gives **gentle, suggestive feedback** on student writing (grammar patterns, clarity, sentence variety, structure). It **doesn’t rewrite** the text — it nudges students with ideas to try.

---

## How students use it
1. **Paste** or type a paragraph.
2. Click **Evaluate** (especially if paste doesn’t auto‑trigger in their browser).
3. Read **Guidance** notes (they’re suggestions, not corrections).
4. Try one or two **Self‑revision prompts**.
5. Optional: **Save revision** (stores a local log on that device).

---

## Features (teacher view)
- **Target level**: A2, B1, B2 – adjusts sensitivity (e.g., long sentence threshold).
- **Focus filters**: show only Grammar / Clarity / Style / Sentence variety / Structure / Punctuation / Readability.
- **Hover to highlight**: in “Spots to experiment with”, hover to highlight the exact sentence in the text box.
- **Transitions coach**: quick buttons for common logical links.
- **Teacher words**: add your own “overused” word list (e.g., *basically, super*) and press **Save list**.
- **Revision log**: students can save a timestamped copy (local to their browser) and export as JSON.
- **Exports**: metrics CSV (words, sentences, average words/sentence, readability, TTR).

> Privacy: The page does not send text anywhere. All analysis happens in the browser. Saved revisions go into the browser’s **localStorage** on that specific device.

---

## Updating the site
- Change something? Just upload a **new `index.html`** to the same repo (**Add file → Upload files** → **Commit changes**).  
- The link stays the same; students will see the new version after refresh.

---

## Troubleshooting
**Nothing happens after paste**  
→ Click **Evaluate**. Some browsers don’t trigger “input” after a paste.

**Clipboard blocked** when pressing “Paste from clipboard”  
→ Browsers sometimes require HTTPS + user action. The app falls back to a message: “Use Ctrl+V, then click Evaluate.”

**Looks unstyled / images missing**  
→ Check that you uploaded **only one file named `index.html`** (and didn’t move it into a folder).

**GitHub Pages switch not visible**  
→ You’re in the repo’s **Settings → Pages** (not your account settings). The repo should be **Public** for the simplest setup.

**Students see old content after you updated**  
→ Ask them to refresh. (Browsers cache Pages.) You can add a tiny version number in the title so they can confirm.

---

## Optional: run it offline
You can also email the **`index.html`** file to students. They can **double‑click** it to open locally.  
Some browser features (like clipboard access) may be stricter in local files — the app will suggest using **Ctrl+C / Ctrl+V** if needed.

---

## Repository layout (simple)
```
your-writing-app/
├─ index.html      # the whole app in one file (what you upload)
└─ README.md       # this guide (optional but recommended)
```

---

## FAQ

**What do A2, B1, B2 mean?**  
They’re CEFR levels (Common European Framework).  
- **A2**: elementary → shorter, simpler sentences expected.  
- **B1**: intermediate (default).  
- **B2**: upper‑intermediate → allows longer sentences, tighter thresholds.

---

## License
Until you add a license file, the default is **all rights reserved** (only you may reuse/modify).  
If you want others to reuse freely, add a `LICENSE` file (e.g., **MIT** license).

---

## Credits
Built with vanilla JavaScript + TailwindCSS. Designed to **guide**, not correct.  
If you want a build‑based React version later, we can add it alongside this single‑file page.

