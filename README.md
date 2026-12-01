# Loom demos

Demo documents for the [Loom](https://github.com/macosswift/Loom) UI engine. The Loom editor reads this repository at runtime, so the demos no longer ship inside apps.

## Layout

| Path | What |
|---|---|
| `engine-manifest.json`, `telegram-manifest.json` | One entry per demo: `id`, `section`, `title`, `summary`, `path`, optional `modules` (`import` path and `file` next to the demo) and `images` (image name → file) |
| `engine/<id>/<id>.loom` | A demo document; modules it imports sit next to it |
| `engine/resources/` | Shared assets (the Message Finder mask and module) |
| `telegram/` | Demos of the Telegram reading API (`demo.telegram.loom`, `Pages/`, mocks and tests); they need a host that provides the Telegram libraries |

Sections: Basics (13), Developer tools (16), Games (7), Game core (8), Loom2D (9), Native + 2D (3), Loom3D (13), Native + 3D (4), Audio (5). Telegram API: 24 pages.

## Running a demo

Open it in the Loom editor's Demo browser: the editor downloads both manifests and the files they list, keeps them in Application Support/Loom Demos and refreshes them in the background (set `LOOM_DEMOS_DIR` to a local checkout to use it instead). From the command line:

```sh
loomc check engine/layout/layout.loom
```

Some demos use host libraries and views that the editor provides (`ui`, `store`, `finder`, `Switch`, `Checkbox`, `Quote`); `loomc check` without that host profile reports them as unknown.

The Live Chat demo remembers the selected chat and message. Choosing another chat clears the previous message ID, even when the new chat is empty. **Clear** removes both IDs from the demo store.

## Versions

Each branch targets an engine version. `main` follows the current engine; a demo that needs a newer engine than the editor running it is listed but not opened.

## Safety

Editors treat these files as untrusted input: source only, compiled in the sandboxed compiler at user trust. Never add compiled `.loomb` files.
