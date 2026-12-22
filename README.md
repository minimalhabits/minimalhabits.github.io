# minimalhabits.github.io

The website of **Minimal Habits**, a small studio that makes apps and games: https://minimalhabits.github.io

It is a plain static site (HTML, CSS and JavaScript, no build step), published by **GitHub Pages** from the `main`
branch. A push to `main` goes live in about two minutes.

**Do not rename this repository.** GitHub Pages serves a `<name>.github.io` repository at that address, so the
site's web address, the App Store and Google Play links to it, and the App Clip setup all depend on this exact name.

## Pages

| File | Page |
| --- | --- |
| `index.html` | Home |
| `apps.html`, `games.html` | Our apps, our games |
| `work.html` | Work with us (enquiry form) |
| `fondo.html`, `fondo-delete-data.html` | Fondo, and how to delete Fondo data |
| `cactara.html`, `privacy-policy.html` | Cactara and its privacy policy |
| `jellup.html`, `jellup-privacy.html`, `jellup-terms.html` | Jellup, its privacy policy and terms |
| `get/jellup.html` | One link for both stores, `/get/jellup`: opens the App Store on iPhone and iPad, Google Play on Android, and shows both on a computer |
| `play/` | Short link for Jellup (the App Clip link); Android goes on to Google Play |
| `brand/` | Brand guidelines |

## Files that must stay where they are

- **`app-ads.txt`** at the root. Ad networks read it from exactly this place. Don't move, rename or edit it
  without a reason from the app that uses it.
- **`.well-known/apple-app-site-association`**. It connects the App Clips to this domain and must stay at this
  path. It lists App Clips only.
- **`.nojekyll`**. It tells GitHub Pages to serve the files as they are, including the `.well-known` folder.
- **`robots.txt`** and **`sitemap.xml`**, for search engines. Add new pages to the sitemap.
- The store pages and policy pages (`fondo.html`, `cactara.html`, `jellup*.html`, `privacy-policy.html`,
  `fondo-delete-data.html`). The app store listings link to them, so their names must not change.

## Folders

- `assets/`: app icons and screenshots used on the pages.
- `media/`: videos and images used by the pages and by scheduled social posts. Keep the whole site well under
  1 GB, because GitHub Pages deploys fail above that. Remove social media files once their posts are scheduled.

## Preview locally

```
python -m http.server 8765
```

Run it in this folder, then open http://localhost:8765.

## Publishing

Commit to `main` and push. Changes are reviewed before they go live.
