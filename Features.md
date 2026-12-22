## Notes

- **Web-page notes:** each note is a white (or grey, in dark mode) page in a sunken frame, with blue underlined links.
- **Headings:** every `# H1` is a navy title bar. `## H2` sits over an etched rule, and headings 2 to 6 are navy (teal in dark mode).
- **Tables:** a raised outer border with sunken cells, spaced like `border=1 cellpadding=4`. Wide tables scroll sideways on phones.
- **Code windows:** code blocks are little windows with an "untitled" title bar and a File / Edit / Search / Help menu bar. In editing view the language label sits in the title bar.
- **Photo frames:** images sit in a raised frame with a small hard shadow. Images inside callouts get a thin border instead.
- **Keys:** bevelled `<kbd>` keys.
- **Editing view:** tags, highlights, code blocks, H2 rules and callout title bars match reading view.

## Callouts

Callouts are small windows with a title bar coloured by type:

| Colour | Types |
|---|---|
| Navy | note, info, todo (also to-do), abstract, example, quote and any other type |
| Green | tip, hint, important, success, check, done |
| Teal | question, help, faq |
| Maroon | warning, caution, attention, danger, error, bug, failure, fail, missing |

Some types get a pixel icon on the title bar: **info** (blue "i"), **question / help / faq** (blue "?"), **warning / caution / attention** (yellow triangle), **danger / error** (red ✕) and **tip / hint / important** (yellow light bulb).

![Callouts with pixel icons](images/callout-icons.png)

### Infobox callouts

`> [!info]` callouts float to the right as small windows, like an infobox on a web page.

```markdown
> [!info] Quick facts
> Text beside the note.
```

- `> [!info|normal]` keeps one in line instead
- `> [!info|left]` floats it to the left
- any callout can float with `|right` or `|left`, for example `> [!tip|right]`
- a callout that doesn't float starts below any floating one, at full width
- floating callouts sit full width in editing view, on phones, and in windows narrower than 760px

## Checkboxes

Square boxes with a pixel tick, plus pixel icons for these task states:

| Write | Shows |
|---|---|
| `- [/]` | in progress |
| `- [-]` | cancelled |
| `- [>]` | forwarded |
| `- [<]` | scheduled |
| `- [!]` | important |
| `- [?]` | question |
| `- [*]` | star |
| `- [i]` | info |

![Checkbox icons](images/checkboxes.png)

## Window and controls

- **Window buttons:** minimize, maximize and close are raised silver buttons with pixel symbols, on Windows and Linux. They tint teal under the pointer, press in when clicked, and show the restore symbol when the window is maximized. Macs keep their own window buttons.
- **Toolbar icons:** the file list buttons, back and forward, note actions, new tab and sidebar toggles are flat until pointed at, then raised.
- **Status bar:** a full-width silver strip along the bottom of the window, with each item in a sunken box (desktop). Style Settings can put it back in Obsidian's corner box.
- **Vault bar:** an etched strip at the bottom left, with the vault name as a raised button.
- **Buttons:** bevelled, with a teal tint on hover. Default buttons are bold, delete buttons are red, and disabled buttons are greyed out with an engraved edge.
- **Scrollbars:** navy thumbs on a dotted track, with raised arrow buttons at each end (desktop).
- **Toggles, radios and sliders:** square sunken toggles (navy when on), round pixel radio buttons, and bevelled slider thumbs.
- **Progress bars:** navy blocks in a sunken track.
- **Clear buttons:** the clear button in search fields, the command palette and the quick switcher is a small square raised button with a pixel cross.
- **Colour pickers:** the accent colour and other colour pickers are square sunken colour wells.
- **Focus:** a dotted line inside buttons when you use the keyboard.

![Window buttons, toolbar, file list and status bar in light and dark mode](images/window.png)

## Windows and popups

- Dialogs, notices and page previews are small windows with a navy title bar.
- Tooltips are pale yellow (olive in dark mode).
- **Settings:** a raised frame around the whole window. Each group in the left list is a group box with its name set into the top line, and each item is a raised button. The open page is pressed in and navy.
- **Settings pages:** the Hotkeys filters are square bevelled buttons (the chosen one is pressed in), hotkeys are drawn as raised keys, and small icon buttons such as reset, add and ⋮ raise on hover and press in when clicked.
- **Command palette:** hotkeys are raised keys, matching Settings.

![Settings window](images/settings.png)

## Search

- **Find and replace in a note (Ctrl+F, Ctrl+H):** a raised silver toolbar under the note's toolbar, with bevelled Previous, Next, Find all, Replace, Replace all and Close buttons that tint teal on hover and press in when clicked.
- **Search pane:** the Search settings button stays pressed in while the options are open, Match case (Aa) is pressed in when on, the options sit in an etched group box, and the result count raises when you point at it.

## File list and sidebars

- A pixel folder before each folder (an open folder when it's expanded) and a navy bar on the open note.
- Each file type has its own pixel icon: notes, HTML, PDF, images, audio, video, canvas and bases.
- The sidebar tabs and the ribbon use pixel icons too: file list, search, bookmarks, backlinks, outgoing links, tags, outline, properties, graph, canvas, quick switcher, command palette, templates, daily notes and new base. Plugin icons keep their own.

## Bases

- Tables have raised headers and `border=1` cells.
- Group headings are silver bars, with sunken cells for group totals and a silver footer.
- Cards are little windows with a navy title bar.
- Rows get a light tint on hover, and toolbar buttons press in while their menu is open.

![Bases table and cards](images/bases.png)

## Graph view

Navy dots on light and teal on dark, with grey link lines. Links to notes that don't exist yet are grey, tags green and attachments olive.

## Canvas and new tab

Canvas cards look like little windows, and the canvas controls and new tab buttons are bevelled.

## Phone and iPad

Built in, with no snippet needed. On iPhone and iPad the theme squares Obsidian's rounded controls, makes the top bar one sunken panel, scrolls wide tables sideways, and folds Properties until tapped. Desktop is unaffected by these rules.

![Classic-Web on a phone](images/screenshot-mobile.png)

## Style Settings options

With the [Style Settings](https://github.com/mgmeyers/obsidian-style-settings) plugin, open Settings → Style Settings → Classic-Web:

| Option | What it does |
|---|---|
| Turn off file-type icons | every file shows the plain page, and open folders keep the closed folder |
| Turn off pixel sidebar and ribbon icons | the sidebar tabs and ribbon use Obsidian's own line icons |
| Turn off the code-block window | code blocks are plain sunken boxes without the title and menu bars |
| Turn off pixel callout icons | callouts use Obsidian's own line icons |
| Turn off the full-width status bar | the status bar goes back to Obsidian's small box in the bottom-right corner |
| Stop info callouts floating | `[!info]` stays in line with the text, as if written `[!info\|normal]`; `\|right` and `\|left` still float any callout |
| Image frames | raised photo frame (default), thin sunken frame, or no frame |

Without the plugin, everything stays on.
