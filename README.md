# vela-site

Static GitHub Pages site for the **Vela** iOS app — same hosting model as `movemint-site`.

| Page | URL |
|------|-----|
| Landing | `https://0xcaneth.github.io/vela-site/` |
| Privacy Policy | `https://0xcaneth.github.io/vela-site/privacy/` |
| Support | `https://0xcaneth.github.io/vela-site/support/` |

Terms of Use are **not** hosted here — the app links to Apple's Standard EULA:
`https://www.apple.com/legal/internet-services/itunes/dev/stdeula/`

## Publishing

1. Create a public repo named `vela-site` under the `0xcaneth` account.
2. Copy the contents of this folder (`index.html`, `privacy/`, `support/`) to the repo root.
3. In the repo: **Settings → Pages → Build and deployment → Source: Deploy from a branch**, branch `main`, folder `/ (root)`.
4. Wait for the Pages build, then verify the three URLs above return HTTP 200.

```bash
# from this directory, after creating an empty vela-site repo:
gh repo create 0xcaneth/vela-site --public --source=. --remote=origin
git -C . init && git -C . add . && git -C . commit -m "Initial Vela site"
git -C . push -u origin main
```

## Where the app references these URLs

`Sources/Features/Settings/LegalURLs.swift` is the single source of truth:

- `LegalURLs.privacy`  → `/privacy/`
- `LegalURLs.support`  → `/support/`
- `LegalURLs.terms`    → Apple Standard EULA

Used by `SettingsView` (Privacy / Terms / Help & Support rows) and `PaywallView`
(Privacy / Terms links). The bundled HTML in `Sources/Resources/Legal/` is the
source content mirrored into `privacy/index.html` here — keep them in sync.

## App Store Connect

Set these in App Store Connect when submitting:

- **Privacy Policy URL**: `https://0xcaneth.github.io/vela-site/privacy/`
- **Support URL**: `https://0xcaneth.github.io/vela-site/support/`
- **EULA**: leave as Apple's standard agreement (default), or paste the stdeula URL.
