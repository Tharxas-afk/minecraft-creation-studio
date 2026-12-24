# Changelog

## 0.2.1 — Fix

* **Library panel drawn over the Hierarchy panel after updating from 0.1.** A panel layout saved by 0.1 does not know the
  new Library panel, and Qt left it unplaced in the top-left corner. After restoring any saved layout (the last session or a
  saved workspace) every panel without a place is now tabbed next to Hierarchy; the rest of the layout is kept.
  Regression tests use a real layout saved by 0.1 (`tests/data/`).

## 0.2.0 — Major update

Built on top of 0.1; no 0.1 feature was removed. Stages in the order they were done:

1. **Analysis** — audited 0.1: hard-coded English, minimal start page, small settings dialog, no clipboard / canvas operations,
   undo snapshots without canvas size, no library, no before/after or 3D preview, import without inspection, no crash recovery.
2. **Home page** — logo, version, language selector, settings, New / Open / Reopen last, recent projects (with missing-folder
   handling and context menu), recent activity feed (from project history), documentation links, quick access. The panels and the
   toolbar are hidden while no project is open ("Home mode"); a start page for an open project with no texture.
3. **UI** — design tokens and a configurable base font size, ~60 icons drawn in code, panel lock, save / delete own workspaces,
   restore default layout, optional fade animations, Library dock.
4. **Localization (English / Russian)** — central catalog `mcs/locales/{en,ru}.json` (~600 keys), live language switching
   without restart, saved between runs, English by default, Qt's own dialogs translated, errors carry translation keys.
5. **Library of original textures** — built from the player's own game: installed versions, any `.jar`, or (optionally) a download
   from Mojang's servers; several versions; update by scanning for new versions; lazy thumbnails; search and categories;
   resolution / format info; open in editor / copy to project; nothing from Mojang is bundled.
6. **Texture Editor 2.0** — Brush (hardness, opacity), Rectangle, Move; copy / cut / paste (system clipboard), clear, fill selection;
   canvas size (crop / pad / scale, anchors), rotate, flip; colour balance with live preview; make colour transparent;
   undo covers all of it, including canvas size.
7. **Preview system** — Result / Original / Compare (draggable before-after divider) / Tiled 3×3; 100 % and fit; backgrounds;
   reference = "as opened" or the original Minecraft texture; **3D view** of blocks and items using real model JSON.
8. **Import / Export 2.0** — import inspects ZIPs, folders and Studio projects first and lets you choose files; export dialog with
   version choice, validation (including texture / model reference paths), content preview and exclusion, warning about unchanged
   Mojang textures.
9. **Projects** — settings split from the manifest (`.mcs/settings.json`), rename, integrity check and repair, crash recovery
   (session lock + snapshots), library version per project.
10. **Settings** — window with Appearance, Language, Editor, Texture Editor, Project, Paths, Performance; every option is wired.

Tests: 66 → 146.
