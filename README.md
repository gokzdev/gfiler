# GFILER Website (GitHub Pages)

## How to Host on GitHub Pages + Enable Setup Download

1. Create a new public repository on GitHub (for example, `gfiler`).
2. Upload all files inside `GFILER-Website/` (`index.html`, `style.css`, `assets/`) to the root of that repository.
3. Go to **Settings → Pages**:
   - Under **Source**, choose **Deploy from a branch**.
   - Select `main` and `/ (root)`, then click **Save**.
4. Go to **Releases → Draft a new release**:
   - Tag version: `v0.4.0`
   - Release title: `GFILER v0.4`
   - Upload your built **`GFILER-Setup.exe`** and **`GFILER-Portable.zip`** (keeping those exact filenames) and click **Publish release**.
5. Open `https://<your-github-username>.github.io/<repo-name>/` — the **Get GFILER for Windows** button will automatically link to your latest GitHub Release `GFILER-Setup.exe` and download it on click!


