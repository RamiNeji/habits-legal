# habits-legal

Public legal pages for the **Habits** Android app, served via GitHub Pages.
Kept in a **separate public repo** because free GitHub Pages only serves public
repos and the app source stays private.

## Before publishing

1. Replace every `ADD-SUPPORT-EMAIL@example.com` in `privacy.html` and `terms.html`
   with a real **dedicated** support address (not a personal/work email).
2. Update the `Last updated` date in both pages if you edit them.

## Publish (one-time)

1. Create a **public** GitHub repo named `habits-legal`.
2. Push these files to `main`:
   ```
   git init
   git add .
   git commit -m "Add privacy + terms pages"
   git branch -M main
   git remote add origin https://github.com/<your-username>/habits-legal.git
   git push -u origin main
   ```
3. In the repo: **Settings → Pages → Source: "Deploy from a branch" → `main` /
   `(root)` → Save**.
4. Wait ~1 minute, then confirm these resolve:
   - `https://<your-username>.github.io/habits-legal/privacy.html`
   - `https://<your-username>.github.io/habits-legal/terms.html`

## Keep in sync with the app

The app links these URLs from `lib/features/premium/data/premium.dart`
(`kPrivacyPolicyUrl`, `kTermsOfServiceUrl`) and from Settings → About. They are
currently set to the `raminej.github.io` host — **if your GitHub username or repo
name differs, update those two constants to match.**
