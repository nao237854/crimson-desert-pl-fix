# crimson-desert-pl-fix

Polish localization fix pack for **Crimson Desert**.

Corrections were **generated mostly with AI** (automated comparison against English reference strings). Expect mistakes, awkward phrasing, or outdated lines. GitHub issues and pull requests are welcome.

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

## Changelog

Mod release history: [`CHANGELOG.md`](CHANGELOG.md). When you ship a new `dist/` version, add an entry there and bump `version` in `modinfo.json` / `polish-fix.json`.

## Repository layout

| Path | Purpose |
| --- | --- |
| [`dist/modinfo.json`](dist/modinfo.json) | Metadata shown in DMM (title, version, description). |
| [`dist/polish-fix.json`](dist/polish-fix.json) | Shippable V3 mod (single file may also embed `modinfo`). |
| [`src/eng/`](src/eng/) | Parsed English string tables used as the source of truth when drafting fixes. |
| [`src/pol/`](src/pol/) | Parsed official Polish string tables for comparison. |
| [`CORRECTIONS.md`](CORRECTIONS.md) | Human-readable review log: string id, English, current Polish, changed Polish (~17 979 rows). |
| [`CHANGELOG.md`](CHANGELOG.md) | Version-to-version release notes for players (complements per-string `CORRECTIONS.md`). |

The `src/` dumps are for authoring and review; players only need `dist/`.

They match the flat JSON produced by [Crimson Desert Localization Builder](https://github.com/nao237854/crimson-desert-localization-builder-public) (unpack English and Polish packages to `localizationstring_*.paloc.json` with `marker`, `key`, `original`, and `translation`). For low-level `.paloc` parsing or V3 table work, [dmm-parser](https://github.com/exodiaprivate-eng/dmm-parser) is also useful.

## Contributing

You can suggest fixes via **pull request** without write access to this repository.

### Workflow

1. **Fork** the repo and create a **branch** on your fork.
2. Compare English and Polish in `src/` (or regenerate dumps with [Localization Builder](https://github.com/nao237854/crimson-desert-localization-builder-public) / [dmm-parser](https://github.com/exodiaprivate-eng/dmm-parser) after a game update).
3. Edit [`CORRECTIONS.md`](CORRECTIONS.md) (four columns: id, English, current Polish, changed Polish) and mirror each kept row in `dist/polish-fix.json` as a V3 `new_record` intent (`entry`, `key`, `field`: `"value"`, `new`).
4. To **revert** a fix, remove the row from `CORRECTIONS.md` and delete the matching intent from `dist/polish-fix.json`.
5. For a mod release, bump `version` in `dist/modinfo.json` and embedded `modinfo` in `polish-fix.json`, and update [`CHANGELOG.md`](CHANGELOG.md).
6. **Push** your branch and open a **pull request** against `main` (note game context, string ids, or `CORRECTIONS.md` lines in the PR description). Maintainers squash-merge when possible; only maintainers merge to `main`.

### Text rules

Placeholders such as `{Key:...}`, `{StaticInfo:...}`, and `<br/>` must stay intact unless the English source changes.

For `{StaticInfo:Type:Id#DisplayName}` tags, put the Polish display name **inside** the `#…` fragment when the English string is tag-only. Do not repeat the same name again after `}` — the game already prints the fragment after `#`.

## License

Unofficial fan work. Crimson Desert is © Pearl Abyss. Not affiliated with or endorsed by Pearl Abyss.