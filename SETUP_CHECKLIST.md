# Sounder GitHub Organization Setup Checklist

Follow these steps in the GitHub Web UI and your local terminal to publish and finalize **Sounder-Music-Player**.

---

## 1. Create & Publish `Sounder-Music-Player/.github`

1. On GitHub, create a new **public** repository inside the `Sounder-Music-Player` organization named exactly **`.github`** (default branch: `main`, do NOT initialize with a README).
2. Push the **contents** of `Sounder_Branding/org-dotgithub/` as the root of that repository:
   ```bash
   cd Sounder_Branding/org-dotgithub
   git init -b main
   git add .
   git commit -m "feat: add Sounder organization profile, brand assets, and health files"
   git remote add origin https://github.com/Sounder-Music-Player/.github.git
   git push -u origin main
   ```
   > Optional: After pushing, you may either keep `Sounder_Branding/org-dotgithub/` in `.gitignore` or remove the local copy so it isn't duplicated inside the `Sounder` Android repo.
3. Visit [https://github.com/Sounder-Music-Player](https://github.com/Sounder-Music-Player) in both **Dark** and **Light** GitHub themes to confirm the `<picture>` SVG hero banners and collapsible Night/Day screenshots render cleanly.
   - *Tip*: If any image client fails to resolve `../assets/...` relative paths, replace them in `profile/README.md` with `https://raw.githubusercontent.com/Sounder-Music-Player/.github/main/assets/...`.

---

## 2. Configure Organization Profile & Security Settings

Go to **Organization → Settings**:

- **Profile**
  - **Profile picture**: Upload `assets/avatar-org.png` (`512×512`, full-bleed Midnight Glass emblem — no double squircle frame).
  - **Display name**: `Sounder Music Player`
  - **Description (bio)**: `It's Your Music. A modern open-source music player for Android — your local library and online streaming in one place.`
  - **Email**: `soundermusicplayer@gmail.com`
  - **Website URL**: `https://github.com/Sounder-Music-Player/Sounder/releases/latest`
  - **Social links**: `https://ko-fi.com/nov0caina` (and optionally Instagram `https://instagram.com/nov0caina`)
  - **Verified domains / README visibility**: Confirm `profile/README.md` is set to visible to everyone.
- **Member privileges**
  - **Base permissions**: `Read` (recommended least privilege).
  - **Repository creation**: Disabled for members (Owners only).
- **Security & analysis**
  - Enable **Private vulnerability reporting** (backs `SECURITY.md`).
  - Enable **Dependabot alerts** and **Secret scanning** (free for public repos).

---

## 3. Transfer `nov0caina/Sounder` → `Sounder-Music-Player/Sounder`

> **IMPORTANT**: After transferring, **do NOT recreate a new repository named `nov0caina/Sounder`**. Keeping that path free ensures GitHub continues redirecting API calls (`api.github.com/repos/nov0caina/Sounder/releases/latest`) and links for existing app installations automatically.

1. Open `https://github.com/nov0caina/Sounder/settings`.
2. Scroll to **Danger Zone → Transfer ownership**.
3. Choose new owner: **`Sounder-Music-Player`**, keep repository name **`Sounder`**, and confirm.
4. Update your local workspace remote URL:
   ```bash
   git remote set-url origin https://github.com/Sounder-Music-Player/Sounder.git
   git remote -v
   ```
5. Review and commit the approved changes from this OpenSpec change, then push to `Sounder-Music-Player/Sounder`.

---

## 4. Polish `Sounder-Music-Player/Sounder` Repository Settings

Open `https://github.com/Sounder-Music-Player/Sounder/settings`:

- **General**
  - **Description**: `It's Your Music. A modern open-source music player for Android — your local library and online streaming in one place.`
  - **Website**: `https://github.com/Sounder-Music-Player/Sounder/releases/latest`
  - **Social preview**: Upload `assets/social-preview.png` (`1280×640`).
  - **Features**: Enable **Discussions**, **Issues**, and **Sponsorships** (reads org `FUNDING.yml` — Ko-fi & PayPal only).
- **Topics** (click the gear icon next to *About*):
  `android`, `kotlin`, `music-player`, `material-3`, `material-you`, `media3`, `exoplayer`, `synced-lyrics`, `open-source`, `gplv3`
- **Discussions categories** (open **Discussions → Categories**):
  - `Announcements` (Maintainers only)
  - `Ideas`
  - `Q&A`
  - `Show & Tell`
  - `Translations`
- **Branches → Branch protection / Rulesets** (for default branch):
  - Require pull request reviews / prevent force pushes and branch deletion.
- **Organization Overview → Pin repositories**:
  - Pin **`Sounder`** and **`.github`**.

---

## 5. Final Verification Checklist

- [ ] `https://github.com/Sounder-Music-Player` displays the dark/light hero banner seamlessly.
- [ ] `avatar-org.png` looks sharp with no double rounded frame.
- [ ] Sharing `https://github.com/Sounder-Music-Player/Sounder` shows the `social-preview.png` card.
- [ ] Opening the **Sponsor** button shows **Ko-fi** and **PayPal** only.
- [ ] Creating a new issue shows **Bug / Crash Report**, **Feature Request**, and Discussions/Security links (zero `OxygenCobalt`/`Auxio`).
- [ ] `Insights → Community` shows green checks for README, Code of Conduct, Contributing, License, Security Policy, and Issue/PR templates.
