# Listen and Repeat — TOEFL iBT 2026 trainer

Static single page. No build step, no dependencies to install.

## Deploy to Vercel

**CLI**
```bash
cd toefl-trainer
npx vercel --prod
```
Accept the defaults. When it asks for a framework, choose **Other**. The URL it
prints is https, which is what the microphone needs.

**GitHub**
Push this folder to a repo, then vercel.com → Add New → Project → import it.
Framework preset: **Other**. Leave the build and output settings empty.

## Run locally instead

```bash
cd toefl-trainer
python3 -m http.server 8000
```
Open http://localhost:8000 — localhost counts as a secure origin, so the mic works.

Opening `index.html` by double-clicking will **not** work for speaking: a
`file://` page cannot get microphone permission. Typing mode still works there.

## Notes

- Chrome or Edge. Safari's speech recognition is unreliable for this.
- History is kept in `localStorage`, per browser. Nothing is uploaded.
- The written analysis in the Report tab calls the Anthropic API directly from
  the browser and needs your own key, pasted into that tab. It is stored in
  `localStorage` and sent only to `api.anthropic.com`. Everything else — the
  drill, the scoring, the log, all the charts — works without a key.
- The `vercel.json` sets `Permissions-Policy: microphone=(self)` so the page is
  allowed to request the mic.

## Where the content comes from

Sentence lengths and structures are calibrated against the official sample
scenario in ETS's *Updated TOEFL iBT Test Overview* (2025). Band logic follows
the scoring guide printed in the same document. Delivery metrics (lead-in
latency, speaking rate) are shown but deliberately excluded from the band,
because that guide scores repeat accuracy and intelligibility only.
