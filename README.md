# Codex Pets

Backups for custom Codex desktop pets.

## Erii

`Erii` is a custom Codex pet: a quiet crimson-haired miko companion holding a tiny yellow duck.

### Installable pet package

Copy this directory into `${CODEX_HOME:-$HOME/.codex}/pets/` if you need to restore the pet:

```text
pets/erii/
  pet.json
  spritesheet.webp
```

Current installed location on the source machine:

```text
/Users/yanghongfei/.codex/pets/erii/
```

### Full production backup

The full hatch-pet run is preserved here:

```text
runs/erii/
```

It includes prompts, reference images, decoded generated rows, extracted frames, final atlas files, validation results, contact sheet, and preview videos.

Useful QA files:

```text
runs/erii/qa/contact-sheet.png
runs/erii/qa/review.json
runs/erii/final/validation.json
runs/erii/qa/videos/
```

### Original generated sources

The original image generation outputs are copied here so this repo does not depend on Codex cache directories:

```text
generated-sources/erii/
```

`00-original-concept.png` is the first character concept image. The numbered `ig_*.png` files are the base pet and row-strip generation outputs recorded during the hatch-pet run.

### Validation status

The final `Erii` spritesheet passed hatch-pet validation:

- Atlas: `1536x1872`
- Format: `WEBP`
- Mode: `RGBA`
- `runs/erii/final/validation.json`: `ok: true`
- `runs/erii/qa/review.json`: `ok: true`

`running-left` was derived by mirroring the checked `running-right` row. The first `waiting` row failed QA and is preserved under `runs/erii/decoded/repair-archive/`; the final `waiting` row is the repaired version.
