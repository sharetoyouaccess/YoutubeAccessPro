# Publishing YoutubeAccessPro 2026.11.02 - step by step

Built file (in the parent folder, not committed to git):

```
YoutubeAccessPro-2026.11.02.nvda-addon
```

Status: this version only adds NVDA 2026.3 compatibility (`lastTestedNVDAVersion = "2026.3"`, `minimumNVDAVersion = "2026.1"`; both valid in the Store's `nvdaAPIVersions.json`). NVDA 2026.3's developer changes (config sections, braille package split, HTML message dialog, touch-tracker and locale deprecations) do not touch any API this add-on uses. Code is otherwise identical to the tested 2026.10.10 build.

## 1. Commit and push (type the commands, do not paste)

```
cd /d "I:\backup cowork\nvda\YoutubeAccessPro\GitHub-Upload"
git add .
git commit -m "2026.11.02: confirm NVDA 2026.3 compatibility, update docs and version"
git push origin main
```

## 2. GitHub Release

1. https://github.com/sharetoyouaccess/YoutubeAccessPro/releases/new
2. Tag `v2026.11.02` -> "Create new tag" -> wait for the confirmation text. Target `main`.
3. Title: `YouTube Access Pro 2026.11.02`
4. Attach `YoutubeAccessPro-2026.11.02.nvda-addon` from the parent folder. Publish.
5. Keep all older releases.

## 3. NVDA Add-on Store

Open https://github.com/nvaccess/addon-datastore/issues/new?template=registerAddon.yml and fill in:

| Field | Value |
|---|---|
| Download URL | `https://github.com/sharetoyouaccess/YoutubeAccessPro/releases/download/v2026.11.02/YoutubeAccessPro-2026.11.02.nvda-addon` |
| Source URL | `https://github.com/sharetoyouaccess/YoutubeAccessPro` |
| Publisher | `Peem Narkkhwan` |
| Channel | `stable` |
| License Name | `GPL v2` |
| License URL | `https://www.gnu.org/licenses/gpl-2.0.html` |

A "potential duplicates" warning is normal. After the auto-PR merges, confirm at
`https://raw.githubusercontent.com/nvaccess/addon-datastore/master/addons/YoutubeAccessPro/2026.11.2.json`.
