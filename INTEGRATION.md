# Integration Guide · DealQuest Phase 3

This is a **drop-in continuation** of the existing DealQuest application flow. There is no backend, no build step, and no required configuration.

## Three ways to use it

### 1. Standalone site (zero changes to DealQuest)

Host `index.html` anywhere static (Vercel, Netlify, GitHub Pages, S3, your own server). Send candidates to the URL after they finish Phase 2.

```
https://<your-host>/                            ← role page + CTA
https://<your-host>/?apply=true                 ← jumps straight into the quest
```

That's it. Nothing else to wire.

### 2. Drop-in handoff from Phase 2 (one line in the existing modal)

In the existing DealQuest game (`/game`), the "Assessment Complete" modal links to a PDF. Swap that link for Phase 3 and pre-fill what the candidate has already given you:

```diff
   <a
     class="btn-download-pdf"
-    href="https://pub-...r2.dev/.../Path-Ventures-Principal-Job-Brief.pdf"
-    download="Path-Ventures-Principal-Job-Brief.pdf"
-    target="_blank"
+    href="https://<your-host>/?apply=true"
+    onclick="
+      window.location.href =
+        'https://<your-host>/?apply=true' +
+        '&linkedin='  + encodeURIComponent(state.linkedinUrl || '') +
+        '&archetype=' + encodeURIComponent(phase2State.archetype || '') +
+        '&score='     + encodeURIComponent(state.lastFinalScore || '');
+      return false;
+    "
   >
-    ▼ DOWNLOAD JOB BRIEF ▼
-    Path Ventures Principal Role · PDF
+    ▶ CONTINUE TO PHASE 3 ▶
+    Submit your application
   </a>
```

Phase 3 reads `linkedin`, `archetype`, and `score` from the URL, pre-fills the LinkedIn field, and shows a "Carried from Phase 2" banner. The PDF can stay as a secondary "view job brief" link if you want.

### 3. Iframe embed inside the existing site

If you'd rather keep candidates on `principal.path.vc` for the whole flow:

```html
<iframe
  src="https://<your-host>/?embed=true&linkedin=…&archetype=…&score=…"
  style="width:100%; height:100vh; border:0; background:#0A0A0F;"
></iframe>
```

`?embed=true` strips the role page, nav, and footer so only the quest renders.

## URL parameters

| Param        | Effect                                                          |
|--------------|-----------------------------------------------------------------|
| `apply=true` | Auto-launches the quest on load                                 |
| `start=true` | Same as `apply=true`                                            |
| `embed=true` | Embed mode: hides host chrome and auto-launches (for iframes)   |
| `linkedin=…` | Pre-fills the LinkedIn URL in step 1                            |
| `archetype=…`| Shown in the "Carried from Phase 2" banner (e.g. `dolphin`)     |
| `score=…`    | Shown in the "Carried from Phase 2" banner (Phase 1 score)      |

## Where applications go

By default, the **Send via Email** button opens the candidate's mail client with everything pre-filled to `jobs@path.vc`. Path receives a normal email. Zero backend.

To take applications via API instead (Resend, Formspree, Attio webhook, your own endpoint), edit the `CONFIG` block near the top of the `<script>` in `index.html`:

```js
const CONFIG = {
  emailTo:        'jobs@path.vc',
  emailSubject:   'Path Ventures Principal Application',
  submitEndpoint: 'https://api.example.com/applications'  // ← set this
};
```

When `submitEndpoint` is set, the form POSTs JSON on submit:

```json
{
  "source": "dealquest-phase-3",
  "submitted_at": "2026-05-05T22:14:33.121Z",
  "linkedin": "https://linkedin.com/in/…",
  "email": "candidate@example.com",
  "video_url": "https://www.loom.com/share/…",
  "why": "…",
  "investment_areas": "…",
  "ideal_firm": "…",
  "carry": { "linkedin": "…", "score": "…", "archetype": "…" }
}
```

The Send via Email and Copy buttons remain available either way as a backstop.

## Theming

All design tokens are CSS custom properties on `:root` in `index.html`. The palette and fonts are 1:1 with the existing DealQuest game so you can edit either codebase and stay consistent.

## License

MIT. Use it, fork it, ship it.
