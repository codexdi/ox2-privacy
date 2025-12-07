# OX2 Privacy Policy

Privacy policy page for OX2 fitness tracking app, hosted on GitHub Pages.

## Setup GitHub Pages

1. Create a new GitHub repository (e.g., `ox2-privacy`)

2. Push this folder to the repository:
   ```bash
   cd ox2-privacy-policy
   git init
   git add .
   git commit -m "Initial privacy policy"
   git branch -M main
   git remote add origin https://github.com/YOUR_USERNAME/ox2-privacy.git
   git push -u origin main
   ```

3. Enable GitHub Pages:
   - Go to repository **Settings** → **Pages**
   - Under "Source", select **Deploy from a branch**
   - Select **main** branch and **/ (root)** folder
   - Click **Save**

4. Your privacy policy will be available at:
   - `https://YOUR_USERNAME.github.io/ox2-privacy/`
   - Russian version: `https://YOUR_USERNAME.github.io/ox2-privacy/?lang=ru`

## URLs for App Store

Use these URLs in your App Store Connect submission:
- **Privacy Policy URL**: `https://YOUR_USERNAME.github.io/ox2-privacy/`
- **Privacy Policy (Russian)**: `https://YOUR_USERNAME.github.io/ox2-privacy/?lang=ru`

## Features

- Responsive design (mobile-friendly)
- English and Russian language support
- Language switcher
- Apple App Store compliant
- Clean, professional design matching OX2 branding

## Customization

Edit `index.html` to update:
- Contact email (currently `privacy@wellzen.app`)
- Company/developer name
- Any policy details specific to your implementation
