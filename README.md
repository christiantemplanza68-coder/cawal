# familycawaling

Simple static photo website.

## Deploy / update on Vercel

1. Upload **both** `index.html` and `family-photo.jpg` to the **top level (root)** of your GitHub repository.
2. Make sure the names are exactly `index.html` and `family-photo.jpg` (lowercase, with the hyphen).
3. Commit/push the changes. Vercel will automatically redeploy if the GitHub repository is connected.
4. If needed in Vercel Project Settings → Build & Development Settings: Framework Preset = Other; Build Command = empty; Output Directory = `.`.

No `vercel.json`, package.json, npm install, or build command is needed.
