# nuri-packs

Downloadable coloring-book packs for the **Nuri** toddler app. Read-only public
content served over HTTPS via GitHub Pages. The app fetches `signed.json`,
lists packs in the parent dashboard, and downloads pages on demand —
**no app update needed to ship new pictures.**

## Layout

```
manifest.json                 list of the coloring packs + per-file sha256
signed.json                   the same list, signed: what the app reads (older apps read manifest.json)
models/                       3D models for Build: list.json, signed.json, logos/, <modelId>/
<packId>/
  <packId>-<slug>.heic        display image (what the child colors)
  <packId>-<slug>-wall.png    flood-fill wall mask, 512 px wide
```

The pack's name is part of every file name because the app's own pictures win a
name. Each page's parts, their names in three languages, their seed points and
the colors "Learn Colors" asks for live inline in `manifest.json`.

## Adding / updating a pack

**Everything here except this file, `privacy.html` and `support.html` is generated** by the app
repo, checked out beside this one. Do not edit a mask or the manifest by hand:
the next build undoes it. In the app repo:

1. Describe the drawing in `Tools/coloring-art.json`, make candidates, look at
   every one, then `Tools/coloring-art.py install <pack>-<slug> <png>`.
2. Mark its parts in `Tools/coloring-pack-parts.json`.
3. `python3 Tools/build-coloring-pages.py <pack>-<slug>` writes the masks,
   checksums and manifest here and raises the version of a pack that changed.
4. `python3 Tools/verify-coloring-alignment.py <pack>-<slug>`, and look at the
   captioned picture it makes.
5. `swift Tools/sign-packs.swift`: without it the app does not see the change.
6. Commit & push here. Pushing is publishing: the app picks it up on the next
   Refresh.

A field added to the manifest must be optional, and `guidedTarget` stays:
older builds of the app read the same file.

## Security model

Read-only public content, no accounts, nothing uploaded. The app enforces:
HTTPS-only, an Ed25519 signature on each list (the key is not in this
repository), no list older than one already seen, per-file SHA-256 verification against the manifest, JSON schema
validation, size caps, and filename sanitization. Downloads are reachable only
behind the parent-dashboard gate.
