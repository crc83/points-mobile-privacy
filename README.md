# Points (Точки) — Privacy Policy site

Static one-page Privacy Policy for the [Points mobile game](../points-mobile/),
hosted on GitHub Pages so the App Store and Google Play listings can link to a
public URL.

## Live URL

After the GitHub repo is created and Pages is enabled, the page will be at:

```
https://crc83.github.io/points-mobile-privacy/
```

Use this URL for both:

- **App Store Connect** → App Privacy → Privacy Policy URL
- **Google Play Console** → App content → Privacy policy

## Files

```
points-mobile-privacy/
├── index.html      # The privacy policy page (English, inline CSS)
├── README.md       # This file
├── .gitignore
└── images/
    ├── icon.png            # 1024×1024 app icon (copied from app)
    ├── adaptive-icon.png   # Android adaptive icon foreground
    └── favicon.png         # Small favicon
```

The icons are copied from `points-mobile/packages/mobile/assets/`. If those
ever change, re-copy them so the privacy page stays in sync visually.

## Initial deploy (one-time)

1. Create a new public repository on GitHub named `points-mobile-privacy`
   under the `crc83` account (no README, no .gitignore — this folder already
   has them).
2. Add the remote and push the existing commit:

   ```bash
   cd ~/Personal/Projects/points-mobile-privacy
   git remote add origin https://github.com/crc83/points-mobile-privacy.git
   git branch -M main
   git push -u origin main
   ```

3. On GitHub, open **Settings → Pages**:
   - **Source**: Deploy from a branch
   - **Branch**: `main` / `(root)`
   - **Save**
4. Within 1–2 minutes the page will be live at the URL above.

## Updating the policy

```bash
cd ~/Personal/Projects/points-mobile-privacy
# edit index.html, bump the "Effective Date" / "Last Updated" line
git add index.html
git commit -m "Update privacy policy"
git push
```

GitHub Pages rebuilds within ~1 minute. Bump the dates whenever the text
changes materially.

## Local preview

```bash
cd ~/Personal/Projects/points-mobile-privacy
python3 -m http.server 8000
# open http://localhost:8000
```

Double-clicking `index.html` also works for a quick read; the HTTP server is
only needed if you want the exact same loading behaviour as production.

## What the policy actually claims

The text in `index.html` is checked against the Points app source — it is
**not** generic boilerplate. The facts asserted come from:

- `points-mobile/packages/mobile/src/state/settingsStore.ts` — the list of
  locally persisted preferences (nickname, theme, default colour, country).
- `points-mobile/packages/mobile/src/state/sessionPersistence.ts` — the
  online-rejoin blob `{code, playerToken}`.
- `points-mobile/packages/mobile/src/state/sessionStore.ts` — what is
  actually sent over the WebSocket when joining or creating an online room.
- `points-mobile/packages/mobile/package.json` — confirms zero analytics /
  Firebase / Sentry / ad SDKs.

If a future change to the App adds a new piece of data (e.g. push tokens, an
account system, analytics), update both the dates and the relevant section
here **before** shipping that release.

## Contact

**Developer:** Serhii Belei
**Email:** sergiy.beley@gmail.com

## License

© 2026 Serhii Belei. All Rights Reserved.
