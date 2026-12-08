# Teoriprov B

A Swedish driving-licence (B) theory practice site. It's fully static: plain HTML, JSON and media files, with no build step and no server code.

## Host it on GitHub Pages

1. Create a new repository on GitHub.
2. Upload everything in this folder to the root of the repository:
   - `index.html`
   - `tests/`
   - `img/`
   - `audio/`
   - `.nojekyll`
3. In the repository, go to **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**, pick `main` and `/ (root)`, and save.
5. After a minute the site is live at `https://<your-user>.github.io/<repo>/`.

## Other hosts and running locally

The same folder works on Netlify, Cloudflare Pages or any static host: drop it in as is.

The page fetches its question files and music, so open it over http, not by double-clicking `index.html`. To run it locally, use either of these:

```
npx serve .
```

```
python -m http.server
```

## Notes

- Progress (scores, mistakes, volume, a quiz in progress) is saved in the visitor's browser (`localStorage`).
- The font comes from Google Fonts. Everything else is in this folder.
- Photo credits are listed on the page under "Bildkällor".
