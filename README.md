# One-Pagers

Printable A4 industry one-pagers for Apromore. Self-contained HTML, system fonts, no external assets except a live QR code.

## Live

Once GitHub Pages is enabled on this repo, the site is at:

`https://scottt1234.github.io/one-pagers/`

## Structure

```
.
├── index.html          # landing page listing all industry variants
├── mining/
│   ├── index.html      # redirects to with-mulesoft.html
│   ├── with-mulesoft.html
│   └── no-mulesoft.html
└── README.md
```

Each industry folder has two variants: `with-mulesoft.html` (includes the Mulesoft band) and `no-mulesoft.html` (without).

## Print

Open any variant in Chrome, ⌘P, A4 portrait, "More settings" → toggle on "Background graphics" so the blue card stripes render. Save as PDF.

## Add a new industry

1. Create a folder, e.g. `fsi/` or `energy/`
2. Add `with-mulesoft.html` and `no-mulesoft.html` (and an `index.html` that redirects to one of them)
3. Add a row to the table in the root `index.html`
4. Commit, push
