# Quarto 1.11 + Extensions: glightbox Path Resolution Bug

## Summary

After installing the `quarto-cite-this` extension and re-rendering the book,
the build failed with a series of `NotFound` and `PermissionDenied` errors
related to glightbox — the library Quarto uses to power the `.lightbox` image
feature.

---

## Root Cause

Quarto 1.11 introduced a bug in how it resolves the path to its built-in
glightbox assets when any third-party extension is installed. Instead of
looking for glightbox in its own installation directory:

```
/Applications/quarto/share/formats/html/glightbox/
```

it constructs the path relative to the **first subdirectory found under
`_extensions/`** in the project. Because `quarto-cite-this` is published under
the `lsbjordao` namespace, Quarto looked for glightbox at:

```
_extensions/lsbjordao/formats/html/glightbox/
```

This directory did not exist, so the build failed.

The issue is unrelated to the `cite-this` extension itself — that extension
does not reference glightbox at all. It is a path-resolution bug in Quarto
1.11's `copyDependencyFile` / `processHtmlDependencies` pipeline.

---

## Errors Encountered (in order)

1. **`NotFound` for `glightbox.min.js`**
   Quarto could not find the main glightbox JavaScript file at the wrong path.

2. **`NotFound` for `lightbox.css`**
   After the first file was supplied, Quarto also needed `lightbox.css` from
   the same wrong path.

3. **`PermissionDenied` on `utime`**
   When the missing files were initially provided as symlinks pointing to
   `/Applications/quarto/share/…`, Quarto tried to copy the symlinks into the
   freeze cache (`.quarto/_freeze/site_libs/quarto-contrib/glightbox/`) and
   failed because it cannot update timestamps (`utime`) on files owned by the
   Quarto installation.

---

## Resolution

### Step 1 — Fix the invalid CSL style name

The `_quarto.yml` configuration for `cite-this` referenced `bibtex` as a
citation style. BibTeX export is an *action* in `cite-this`, not a CSL style.
The valid built-in styles are: `apa`, `abnt`, `chicago`, `harvard`, `ieee`,
`mla`, `vancouver`.

Changed in `_quarto.yml`:

```yaml
# Before
styles: [apa, bibtex]

# After
styles: [apa, chicago, ieee]
```

### Step 2 — Create the expected directory with real file copies

Created the directory Quarto incorrectly looks for:

```
_extensions/lsbjordao/formats/html/glightbox/
```

and populated it with **real copies** (not symlinks) of the three glightbox
files from the Quarto installation:

```bash
mkdir -p _extensions/lsbjordao/formats/html/glightbox/

# Copy files (symlinks will not work — Quarto needs to set timestamps)
cat /Applications/quarto/share/formats/html/glightbox/glightbox.min.js  > _extensions/lsbjordao/formats/html/glightbox/glightbox.min.js
cat /Applications/quarto/share/formats/html/glightbox/glightbox.min.css > _extensions/lsbjordao/formats/html/glightbox/glightbox.min.css
cat /Applications/quarto/share/formats/html/glightbox/lightbox.css      > _extensions/lsbjordao/formats/html/glightbox/lightbox.css
```

Symlinks were tried first but caused the `PermissionDenied / utime` error
because Quarto's freeze mechanism tries to set file timestamps on the copy
destination, which fails when the symlink target is owned by the Quarto
installation.

### Step 3 — Clear the stale freeze cache

The `.quarto/_freeze/site_libs/quarto-contrib/glightbox/` directory had been
partially written during a failed render and contained locked/stale entries.
It was removed so Quarto could rebuild it cleanly:

```bash
rm -rf .quarto/_freeze/site_libs/quarto-contrib/glightbox
```

---

## Notes

- This workaround ties the copied glightbox files to the Quarto version in use
  at the time (`1.11.9`). If Quarto is updated and glightbox changes, the
  copies in `_extensions/lsbjordao/formats/html/glightbox/` should be
  refreshed from the new installation.
- These files should be committed to the repository so other contributors do
  not hit the same error.
- The bug should be reported to the Quarto project:
  https://github.com/quarto-dev/quarto-cli/issues
