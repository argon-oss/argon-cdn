# argon-cdn

Static brand resources and assets for [Argon OSS](https://github.com/argon-oss), served via
[jsDelivr](https://www.jsdelivr.com/gh/argon-oss/argon-cdn) and GitHub Pages.

## URL patterns

| Service | Pattern |
|---|---|
| jsDelivr (pinned) | `https://cdn.jsdelivr.net/gh/argon-oss/argon-cdn@<commit-or-tag>/<path>` |
| jsDelivr (latest `main`) | `https://cdn.jsdelivr.net/gh/argon-oss/argon-cdn@main/<path>` |
| GitHub Pages | `https://argon-oss.github.io/argon-cdn/<path>` |

Pin a commit or tag for stable references. Release tags follow `vX.Y.Z`; `@v3` is the current
pinned tag for the design bundle and favicon set, while `@v2` remains the avatar pin (sites may
keep avatar URLs on `@v2`). `@v1` points at the first avatar revision and is kept for history.

## Avatars

| File | Size | Use |
|---|---|---|
| `avatar/avatar-dark.png` | 1024×1024 | Colour on dark UI |
| `avatar/avatar-light.png` | 1024×1024 | Colour on light UI |

Dark and light variants are required; GitHub organisation avatars are applied manually in the
organisation profile settings.

## Design bundle

`design/argon.css` is the one shared stylesheet for all Argon OSS sites, pinned at:

```
https://cdn.jsdelivr.net/gh/argon-oss/argon-cdn@v3/design/argon.css
```

Every Argon site links this pinned URL and keeps no local CSS. See [`design/README.md`](design/README.md)
for the class contract and the rule that changes ship under a new tag (never move a tag).

## Favicons

Built from `avatar/avatar-dark.png` and pinned under `@v3`
(`https://cdn.jsdelivr.net/gh/argon-oss/argon-cdn@v3/favicon/...`):

| File | Size | Use |
|---|---|---|
| `favicon.ico` | 16/32/48 | Legacy ICO |
| `favicon-16.png` | 16×16 | Browser tab |
| `favicon-32.png` | 32×32 | Browser tab |
| `favicon-48.png` | 48×48 | Browser tab |
| `apple-touch-icon.png` | 180×180 | Apple touch icon |

## Adding an asset

Add the file under a topic directory, update this README, commit and push to `main`. Do not
reference another repository's build output from here.
