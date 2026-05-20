# Mulligan Market — Stable backup workflow

## Files

| File | Role |
|------|------|
| `index.html` | Live / experimental storefront (deployed via Cloudflare) |
| `index2.html` | **Stable backup** — only update when a version is tested and trusted |

Current stable tag: **`stable-v7.5.0`** → `index2.html` (v7.5.0)

## Before risky changes on `index.html`

1. Confirm `index2.html` still reflects the last good version.
2. Commit and tag if you changed the stable copy:

```bash
git add index2.html
git commit -m "Update stable backup to v7.x.x"
git tag -a stable-v7.x.x -m "Known-good storefront backup"
git push origin main --tags
```

## Restore live site from stable backup

```bash
cp index2.html index.html
```

Then deploy as usual (Wrangler / Cloudflare).

## Restore `index2.html` from a git tag

```bash
git show stable-v7.5.0:index2.html > index2.html
```

## List stable tags

```bash
git tag -l "stable-*"
```

## Push backups off this machine

```bash
git push origin main
git push origin --tags
```

Keep at least one remote (e.g. GitHub) so stable snapshots survive drive or sync issues.
