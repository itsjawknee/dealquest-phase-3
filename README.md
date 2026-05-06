# DealQuest · Phase 3

The missing application flow for [principal.path.vc](https://principal.path.vc/).

DealQuest does Phase 1 (Sourcing) and Phase 2 (VC DNA) beautifully, then ends with a PDF and an email-us instruction. **This is what Phase 3 could look like:** a themed application quest that picks up exactly where the game leaves off, on the same palette and the same sound design, with zero backend required to ship it.

```
~10 KB of HTML.   No build.   No dependencies.   Drag, drop, done.
```

## What's in the box

```
dealquest-phase-3/
├── index.html        ← the entire site (role page + 4-step quest)
├── INTEGRATION.md    ← three ways to plug this in (1 minute, 5 minutes, 0 minutes)
├── vercel.json       ← static deploy config, optional
├── LICENSE           ← MIT
└── README.md         ← you are here
```

## Try it in 30 seconds

Any static server works. Pick one:

```bash
python3 -m http.server          # serves on :8000
npx serve .                     # serves on :3000
```

Then open the URL it prints and append any of these paths:

| Path                                                       | What you'll see                                  |
|------------------------------------------------------------|--------------------------------------------------|
| `/`                                                        | Role page + CTA                                  |
| `/?apply=true`                                             | Jumps straight into the quest                    |
| `/?apply=true&linkedin=…&archetype=dolphin&score=84200`    | Quest with Phase 2 carry-over banner             |
| `/?embed=true`                                             | Iframe-ready: no nav, no footer, quest only      |

## How it ships to candidates

Submit pops a `mailto:` to `jobs@path.vc` with the four answers pre-formatted in the body. Candidate clicks send. Path receives a normal email. **No API keys, no env vars, no infra.**

If/when you want a real backend (Resend, Formspree, Attio, your own endpoint), set one line in the `CONFIG` block at the top of the `<script>` and the form starts POSTing JSON instead. The mailto and copy buttons stay available as backstops.

## Integration

See [`INTEGRATION.md`](./INTEGRATION.md) for the three drop-in paths:

1. **Standalone link** — host it, send candidates the URL, done
2. **Patched modal** — one-line edit to the existing DealQuest "Assessment Complete" modal so it deep-links to Phase 3 with `linkedin` / `archetype` / `score` already filled in
3. **Iframe embed** — `?embed=true` strips the host chrome so it can live inside `principal.path.vc` directly

## Stack

- One static HTML file, ~65 KB
- Press Start 2P + Space Grotesk via Google Fonts (only network dependency)
- Web Audio API for the chiptune SFX
- No framework. No build. No npm.

Inherits the DealQuest design tokens 1:1: same palette (`#39FF14`, `#FF2D95`, `#00D4FF`, `#FFE600`, `#BF40FF` on `#0A0A0F`), same fonts, same scanline overlay, same neon button language.

## Deploy

```bash
vercel              # static deploy, no build
# or just drop index.html on any static host
```

## License

MIT. Yours to ship.
