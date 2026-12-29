# Argon design bundle

`design/argon.css` is the single shared stylesheet for all Argon OSS sites (the organisation
landing page, `glyph`, `garnet`, and future projects). It is the merged union of the three site
forks so that every existing class keeps its contract; the three sites carry no local CSS.

## Pinned URL

Sites link the immutable tag URL:

```
https://cdn.jsdelivr.net/gh/argon-oss/argon-cdn@v3/design/argon.css
```

`@v3` also pins the shared favicon set under `favicon/`.

## Class contract

Class names, token names and `:root` values are a public contract shared by all sites. Do not
rename, remove or repurpose a class when editing the bundle; sites are migrated independently and
must not break on a stylesheet update.

Design rules: dark-only, one accent (`#7ee787`), mono-first, borders only — no gradients, no
shadows, no blur, no hover motion, no transitions, no traffic-light dots, no pill badges.

## Changing the bundle

1. Edit `design/argon.css` (plain static CSS, no build step or imports), update this README if the
   contract changed, commit and push to `main`.
2. Tag the new commit (`v4`, then `v5`, …) and push the tag. Never move an existing tag: pinned
   URLs must stay immutable so already-deployed sites keep their exact stylesheet.

Sites must not carry local CSS or inline `<style>` copies of bundle rules.
