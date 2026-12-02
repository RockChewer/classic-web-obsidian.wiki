# FAQ

**The window buttons on my Mac didn't change.**
Macs use their own coloured window buttons, which themes can't restyle. The pixel window buttons only appear on Windows and Linux.

**Does the theme include a font?**
No. It names fonts most computers already have: Verdana for note text, Tahoma for the interface (DejaVu Sans on Linux), and Times New Roman or a look-alike for `##` and `###` headings. Your computer uses the first one it has. You can pick your own fonts in Settings → Appearance.

**I changed the accent colour and nothing happened.**
Classic-Web uses its own navy and teal, so the accent colour setting doesn't recolour it.

**The theme updated but looks the same.**
Reload Obsidian: open the command palette (Ctrl/Cmd + P) and run "Reload app without saving".

**Does it work on phones and tablets?**
Yes. iPhone and iPad styling is built in. Android should work too but hasn't been tested.

**Which systems has it been tested on?**
Linux Mint, Windows 11, iPhone and iPad. macOS should work but hasn't been tested.

**A CSS snippet of mine doesn't override the theme.**
The theme uses stronger selectors instead of `!important`. Adding `!important` to the line in your snippet will make it win.

**How do I float a callout or keep an info callout in line?**
See [Infobox callouts](Features#infobox-callouts).

## Reporting a problem

Open an [issue](https://github.com/RockChewer/classic-web-obsidian/issues) with:

- what looks wrong and where (for example, "the Kanban date picker")
- light or dark mode
- your Obsidian version, and Windows, macOS, Linux, iPhone, iPad or Android
- a screenshot if you can
- which community plugins are involved, if any
