# Ledgerline — Accounting Suite

A self-contained accounting suite built as a single-page React application. The
entire app lives in [`index.html`](index.html) — no build step, no backend. React,
ReactDOM, Babel, and qrcode-generator are loaded from CDNs, and data is stored in
the browser.

## Run locally

Just open `index.html` in a browser, or serve the folder:

```bash
npx serve .
```

## Deploy (GitHub Pages)

This repo is configured to be served as a static site. After pushing, enable Pages:

**Settings → Pages → Source: `main` branch / root**

The app will be live at `https://<username>.github.io/Ledgerline-Accounting/`.

## Note

JSX is transpiled in the browser via Babel Standalone, which is convenient for a
demo but slower than a pre-compiled build. For heavy production use, consider
pre-compiling the JSX.
