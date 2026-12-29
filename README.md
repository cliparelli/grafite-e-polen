# Grafite e Polen

![Grafite, the dark mode](docs/grafite.png)
![Polen, the light mode](docs/polen.png)

An Obsidian theme with two rooms: **Grafite**, a cool, quiet dark mode for code and projects, and **Polen**, warm paper with brown ink for reading and long writing. The note font changes with the mode (Inter in dark, Pagella in light), so text rewraps when you switch.

[Português](README.pt-BR.md)

## Install
In Obsidian: **Settings → Appearance → Themes → Manage**, search for "Grafite e Polen", then **Install and use**.

Leave the text, interface and monospace fonts in Appearance empty, otherwise they override the theme's fonts.

## Emphasis in color
Bold is red, italic is blue, both together are orange. This is the theme's signature; if you prefer plain text, enable **Plain emphasis** in Style Settings.

## Settings
Optional, through the [Style Settings](https://github.com/community-archive/obsidian-style-settings) plugin. The theme works fully without it.

| Setting | Default |
|---|---|
| Single font (Inter in both modes) | off |
| Plain emphasis | off |
| Colored headings | off |
| Compact density | off |
| Turn off folder colors | off |
| Line width (600–900px) | 720 dark, 680 light |

## Folder colors
Folders whose names start with `00` to `08`, `99` or `999` get their own color, for example `00. Maps` or `999. Templates`.

## Callouts
Each one answers to an English and a Portuguese name.

| Callout | For |
|---|---|
| `[!risk]` / `[!risco]` | Where this fails |
| `[!decision]` / `[!decisao]` | Decisions and trade-offs |
| `[!verse]` / `[!versiculo]` | Quoted reference text, set in Pagella |
| `[!idea]` / `[!ideia]` | A loose note |
| `[!pareto]` | The 20% that matters |

## Note classes
Add to the `cssclasses` property:

- `gp-reading` (or `leitura`): Pagella and a shorter, airier line, also in dark mode.
- `gp-wide` (or `larga`): no line width limit, for tables and diagrams.
- `myTable`: full table grid with a filled header.

## Tested on
- Obsidian 1.16.2 on Windows 11.
- Mobile layout through desktop emulation only.

Not yet tested: Android or iOS devices, macOS, Linux, right-to-left interfaces, forced colors. Reports are welcome.

## Support
Supported: the current Obsidian version and its native features.

## About theme.css
The long unreadable part is the embedded fonts, base64-encoded so the theme never loads anything from the network. Readable sources are in [`src/`](src/), the fonts in [`fonts/`](fonts/), and [`scripts/build.mjs`](scripts/build.mjs) assembles them.

## Credits and licenses
- Theme: [MIT](LICENSE).
- TeX Gyre Pagella, subset and renamed "GP Polen Serif": [GUST Font License](licenses/GUST-FONT-LICENSE.txt).
- JetBrains Mono, subset and renamed "GP Polen Mono": [OFL 1.1](licenses/JetBrainsMono-OFL.txt).
- Folder colors adapted from [Obsidian Colored Sidebar Items](https://github.com/CyanVoxel/Obsidian-Colored-Sidebar) by CyanVoxel: [MIT](licenses/Colored-Sidebar-MIT.txt).
