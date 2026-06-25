# BJ Kito — Bio Site

Single-page biography and CV site for BJ Kito: strategist, systems architect, and inventor of XQ.

## Preview locally

```bash
npx serve .
```

Or open `index.html` directly in a browser.

## Stack

Standalone HTML with inline CSS and vanilla JavaScript. No build step, no frameworks, no external font dependencies.

## Publish to GitHub

The local repo is initialized on `main` with `origin` set to `git@github.com:Pervae/bjkito.git`.

```bash
gh auth login -h github.com
gh repo create Pervae/bjkito --public --source=. --remote=origin --push
```

If the repo already exists:

```bash
git push -u origin main
```

## Hosting

Hosting is configured separately. Update the canonical URL and Open Graph `og:url` / `og:image` in `index.html` when the production domain is set.
