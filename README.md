# crimson-desert-pl-fix

Community corrections for the official Polish localization in **Crimson Desert**. The mod applies per-string edits on top of the vanilla `localizationstring_pol.paloc` table so fixes compose with other mods instead of replacing the whole language file.

**Author:** nao580 · **Version:** 1.0.0

After a major game patch, string keys or categories may shift; re-validate against fresh dumps before updating the mod.

## Install (Definitive Mod Manager)

You need [Definitive Mod Manager (DMM)](https://www.nexusmods.com/crimsondesert/mods/38) for Crimson Desert.

1. Copy the contents of [`dist/`](dist/) into a folder under your DMM `mods/` directory, for example:

   ```
   mods/crimson-desert-pl-fix/
   ├── modinfo.json
   └── polish-fix.json
   ```

2. Enable the mod in DMM and start the game with Polish selected.

The intents file uses **V3** format (`"format": 3`, `"format_minor": 1`) and targets `localizationstring_pol.paloc`. DMM applies **17 979** `new_record` intents (string `entry` + category `key` + corrected `value`). See the [V3 Mod Guide](https://www.nexusmods.com/crimsondesert/articles/65) on Nexus for how localization intents work.

If something fails to apply, check `mount_log.txt` next to the DMM executable for `[V3_COLLECT]` / `[V3_APPLY]` lines.

## Repository layout

| Path | Purpose |
| --- | --- |
| [`dist/modinfo.json`](dist/modinfo.json) | Metadata shown in DMM (title, version, description). |
| [`dist/polish-fix.json`](dist/polish-fix.json) | Shippable V3 mod (single file may also embed `modinfo`). |
| [`src/eng/`](src/eng/) | Parsed English string tables used as the source of truth when drafting fixes. |
| [`src/pol/`](src/pol/) | Parsed official Polish string tables for comparison. |
| [`CHANGE-TABLE.md`](CHANGE-TABLE.md) | Human-readable review log: string id, English, current Polish, suggested Polish (~17 979 rows). |

The `src/` dumps are for authoring and review; players only need `dist/`.

They match the flat JSON produced by [Crimson Desert Localization Builder](https://github.com/nao237854/crimson-desert-localization-builder-public) (unpack English and Polish packages to `localizationstring_*.paloc.json` with `marker`, `key`, `original`, and `translation`). For low-level `.paloc` parsing or V3 table work, [dmm-parser](https://github.com/exodiaprivate-eng/dmm-parser) is also useful.

## Contributing

1. Compare English and Polish entries in `src/` (or regenerate dumps with Localization Builder and/or dmm-parser after a game update).
2. Record proposals in `CHANGE-TABLE.md` (keep the four-column table format).
3. Regenerate or update `dist/polish-fix.json` so each accepted suggestion becomes a matching V3 intent (`entry`, `key`, `field`: `"value"`, `new`).
4. Bump `version` in `dist/modinfo.json` (and the embedded `modinfo` in `polish-fix.json` if you keep them in sync).

Placeholders such as `{Key:...}`, `{StaticInfo:...}`, and `<br/>` must stay intact unless the English source changes.

## License

Unofficial fan work. Crimson Desert is © Pearl Abyss. Not affiliated with or endorsed by Pearl Abyss.