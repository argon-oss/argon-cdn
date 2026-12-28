# argon-cdn

Static brand resources and assets for [Argon OSS](https://github.com/argon-oss), served via
[jsDelivr](https://www.jsdelivr.com/gh/argon-oss/argon-cdn) and GitHub Pages.

## URL patterns

| Service | Pattern |
|---|---|
| jsDelivr (pinned) | `https://cdn.jsdelivr.net/gh/argon-oss/argon-cdn@<commit-or-tag>/<path>` |
| jsDelivr (latest `main`) | `https://cdn.jsdelivr.net/gh/argon-oss/argon-cdn@main/<path>` |
| GitHub Pages | `https://argon-oss.github.io/argon-cdn/<path>` |

Pin a commit or tag for stable references. Release tags follow `vX.Y.Z`; the current pinned tag used by all Argon OSS sites is `v2` (`@v1` points at the first avatar revision and is kept for history).

## Avatars

| File | Size | Use |
|---|---|---|
| `avatar/avatar-dark.png` | 1024×1024 | Colour on dark UI |
| `avatar/avatar-light.png` | 1024×1024 | Colour on light UI |

Dark and light variants are required; GitHub organisation avatars are applied manually in the
organisation profile settings.

## Adding an asset

Add the file under a topic directory, update this README, commit and push to `main`. Do not
reference another repository's build output from here.
