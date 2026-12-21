# Language packs

Typing Practice ships with English only. Every other language is a JSON
**language pack** listed in an online catalog (`index.json`). The app downloads a
pack when someone clicks **Get** in the Language Library, saves it in
`~/Library/Containers/com.arifeuer.typingpractice/Data/Library/Application Support/Languages/`,
and uses it offline from then on.

## Catalog: `index.json`

```json
{
  "version": 1,
  "languages": [
    { "id": "he", "name": "Hebrew", "nativeName": "עברית", "version": 1,
      "file": "he.json", "bytes": 20508, "summary": "Short description shown in the library." }
  ]
}
```

- `id` — language code; must match the pack's own `id`.
- `version` — integer. When it's higher than the installed pack's version the app shows **Update**.
- `file` — path of the pack, relative to `index.json`.
- `bytes` — file size, shown in the library (packs over 5 MB are rejected).
- `summary` — optional one-line description.

## Pack file (`LanguagePack` in `TypingPractice/Model/Types.swift`)

| Field | Meaning |
| --- | --- |
| `id`, `version`, `name`, `nativeName` | Same as the catalog entry. |
| `rightToLeft` | `true` for Hebrew, Aramaic, Arabic… |
| `font` | `"monospaced"` for the system monospaced font, or a font family name (e.g. `"Arial Hebrew"`). |
| `sentencesTitle` | Name of the Sentences mode (e.g. `"Gemara"`). |
| `lessonPunctuation` | Punctuation mixed into lessons that allow it. |
| `finalLetters` | Letters that only end words (e.g. `"ךםןףץ"`); never placed mid-word in drills. |
| `keyboardNote` | Optional hint on the start screen. |
| `layouts` | One or more keyboard layouts (below). The user picks one. |
| `words`, `sentences` | Practice text. Must not be empty. |
| `paragraphs` | Text for Pages mode. Empty means pages are built from sentences. |

Each **layout** (`KeyboardLayout`):

- `id`, `name` — e.g. `"standard"`, `"Standard Hebrew"`.
- `rows` — on-screen keyboard rows of keys `{ "c": "ש", "hint": "a", "shift": null }`:
  the character typed, the English letter printed on the Mac key, and an optional shifted character.
- `home` — home-row characters that get a bump.
- `shifted` — shifted character → unshifted character on the same key.
- `physicalKeys` — **macOS virtual key code** (as a string) → `[character, characterWithShift]`.
  This is how the app types the language by physical key position, so the
  Mac's input source doesn't need to change. Codes are the `kVK_ANSI_*` values
  from Carbon's `Events.h` (e.g. `"0"` = A, `"1"` = S, `"12"` = Q, `"49"` = Space).
  Leave it empty to use whatever the Mac keyboard types.
- `lessons` — `{ "name": "1. Home row: כ ח", "keys": "כח", "punctuation": false }`. Must not be empty.

## Hosting

1. Upload `index.json` and the pack files to any static HTTPS host
   (GitHub Pages works well). The default catalog URL is in
   `LanguageStore.defaultCatalogURL`.
2. **Push an update:** edit the pack, bump `version` in both the pack and its
   `index.json` entry, update `bytes`, and upload.
3. **Add a language:** add `xx.json` and a new entry in `index.json`.

## Testing locally

```sh
tools/serve-packs.sh            # serves this folder on http://localhost:8765
defaults write com.arifeuer.typingpractice tp_catalogURL http://localhost:8765/index.json
```

Relaunch the app and open the Language Library. Remove the override with
`defaults delete com.arifeuer.typingpractice tp_catalogURL`.
