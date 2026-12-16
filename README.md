# AI Builder Publisher — Legal Site

Static legal pages for the TikTok Developer App **AI Builder Publisher**:

- `index.html`
- `terms.html`
- `privacy.html`
- `styles.css`
- `.nojekyll`
- `.github/workflows/pages.yml`

## 1. Operator identity (filled)

The pages now contain these operator details; no placeholders remain:

- Operator: **Andry Project**
- Contact: **andrsimolon8@gmail.com**
- Jurisdiction / governing law: **Indonesia**

The pages describe the actual local Desktop OAuth flow: loopback Redirect URI `http://127.0.0.1:8787/tiktok/oauth/callback`, PKCE `S256` (hex SHA-256 challenge), single-use CSRF `state`, Windows Credential Manager storage, and private `SELF_ONLY` behavior until TikTok audit approval. They do not claim the application is a public or wide-audience platform.

## 2. Publish with GitHub Pages (operator login required)

`gh` is still not installed/authenticated on this machine, and no public URL has been verified. GitHub Pages publication requires the operator to log in in a browser; never paste tokens or passwords into files or chat.

1. Install GitHub CLI and authenticate in a browser/device flow:
   ```powershell
   winget install --id GitHub.cli --exact
   # If winget is unavailable, download GitHub CLI from https://cli.github.com/
   gh auth login --web
   ```
   If push authentication is not configured afterwards, run `gh auth setup-git`.
2. Copy only the legal-site contents to a standalone folder, then create the public repository and push:
   ```powershell
   $dest = Join-Path $env:TEMP "ai-builder-legal"
   if (Test-Path $dest) { Remove-Item -Recurse -Force $dest }
   New-Item -ItemType Directory -Path $dest | Out-Null
   Copy-Item -Path "D:\AI-BUILDER\legal-site\*" -Destination $dest -Recurse -Force
   Set-Location $dest
   git init -b main
   git add .
   git commit -m "Add AI Builder Publisher legal pages"
   gh repo create ai-builder-legal --public --source . --push --remote origin
   $owner = gh api user -q .login
   ```
   Do not push the rest of `D:\AI-BUILDER` to this public repository.
3. Enable GitHub Pages with GitHub Actions:
   ```powershell
   gh api -X POST "repos/$owner/ai-builder-legal/pages" -f build_type=workflow
   ```
   If that returns an error (for example because Pages is already configured), open the repository in the browser and set **Settings → Pages → Build and deployment → Source: GitHub Actions**. Then check the workflow run:
   ```powershell
   gh run list --repo "$owner/ai-builder-legal" --limit 5
   ```
4. After the `Deploy AI Builder Publisher legal pages` workflow completes, verify both public URLs return HTTP 200:
   ```powershell
   Invoke-WebRequest -UseBasicParsing "https://$owner.github.io/ai-builder-legal/terms.html"
   Invoke-WebRequest -UseBasicParsing "https://$owner.github.io/ai-builder-legal/privacy.html"
   ```
   Also check `https://$owner.github.io/ai-builder-legal/` and keep the final URLs for the TikTok Developer App.
5. Add the verified HTTPS URLs to the TikTok Developer App **AI Builder Publisher** fields (Terms of Service URL and Privacy Policy URL). Only report the pages as online after the requests actually return 200.

No public URL is invented by this repository; the Pages URLs depend on the operator's GitHub account and the workflow result.
