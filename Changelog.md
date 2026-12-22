Newest first. Each version's files are on the [releases page](https://github.com/RockChewer/classic-web-obsidian/releases).

## 1.0.9

Fixes for in-note search, Bases tables, list properties and the new 1.0.8 controls. Requires Obsidian 1.15 or newer.

**Fixed**
- In-note search, light mode: the current match inside an `# H1` title bar is readable again in editing view, and its outline shows on both the page and the title bar
- In-note search on iPhone and iPad: the buttons are back to full touch size and line up with the text field
- In-note search on desktop: the close button lines up with the other buttons
- Bases: table rows keep their stripe colour while you scroll
- Properties: aliases and other list properties have space around their text
- Colour pickers: the sunken edge shows on all four sides
- Search pane on phones: the search options box has square corners
- Settings, light mode: lists under a filter box, such as Hotkeys, have their top line back

## 1.0.8

Bevelled search bars and buttons, a classic Settings window, and a navy and teal graph, tested on Windows 11. Requires Obsidian 1.15 or newer.

**Added**
- In-note search and replace (Ctrl+F, Ctrl+H): a raised silver toolbar with bevelled Previous, Next, Find all, Replace, Replace all and Close buttons
- Search pane: the Search settings button and Match case are bevelled buttons that stay pressed in while on, the search options sit in an etched group box, and the result count raises on hover
- Settings: the Hotkeys filters (All, Assigned, Assigned by me, Unassigned) are square bevelled buttons, hotkeys are drawn as raised keycaps, and the small icon buttons (reset, add, menu, folder) are raised on hover and pressed in when clicked
- Command palette: hotkeys are raised keycaps, matching Settings
- Clear and close buttons in search fields, the command palette and the quick switcher are small square buttons with a pixel cross instead of a round one
- Graph view: navy dots on light and teal on dark, grey link lines, tags in green and attachments in olive
- Colour pickers, such as the accent colour in Appearance, are square sunken colour wells instead of round dots

## 1.0.7

A pixel light bulb for tips, three more Style Settings switches, and fixes for floating info callouts, tested on Windows 11. Requires Obsidian 1.15 or newer.

**Added**
- Callouts: tips (`[!tip]`, `[!hint]`, `[!important]`) show a pixel light bulb instead of the flame
- Callouts: `[!to-do]` and `[!to do]` look like `[!todo]`
- Style Settings: turn off the pixel callout icons, turn off the full-width status bar (it goes back to the small box in the corner), or stop `[!info]` callouts floating so they stay in line with the text

**Fixed**
- `[!info|left]` now floats left as described; it used to float right
- In windows narrower than 760px, `[!info]` and `[!info|right]` no longer float, matching every other callout
- A callout that doesn't float now starts below a floating one at full width, instead of squeezing in beside it
- With "Stop info callouts floating" on, `[!info|left]` and `[!info|right]` keep their centred title

## 1.0.6

Pixel icons for file types and the sidebars, code blocks as windows, photo frames, and Style Settings options, tested on Windows 11. Requires Obsidian 1.15 or newer.

**Added**
- File list: each file type has its own pixel icon: HTML, PDF, images, audio, video, canvas and bases (notes keep the page)
- File list: open folders show an open folder
- Sidebar tabs and ribbon: pixel icons for the file list, search, bookmarks, backlinks, outgoing links, tags, outline, properties, graph, canvas, quick switcher, command palette, templates, daily notes and new base. Plugin icons keep their own
- Code blocks: a little window with an "untitled" title bar and a File / Edit / Search / Help menu bar, in reading and editing view. The language label sits in the title bar in white
- Images: a raised photo frame with a small hard shadow; images inside callouts get a thin border
- Style Settings: turn off the file-type icons, the pixel sidebar and ribbon icons, or the code windows, and choose raised, thin sunken or no image frames. Without the plugin everything stays on

**Changed**
- The theme file is smaller and tidier: the pixel art is drawn more compactly, and the released file has no comments (the commented source is `src/theme.css` in the repository)

## 1.0.5

Retro window controls, pixel icons, a teal hover and more plugin styling, tested on Windows 11. Requires Obsidian 1.15 or newer.

**Added**
- Window buttons: minimize, maximize and close are raised silver buttons with pixel symbols, spaced apart. They tint teal under the pointer, press in when clicked, and show the restore symbol when the window is maximized (Windows and Linux)
- Scrollbars: raised arrow buttons at each end
- Radio buttons: round pixel radios with a sunken ring
- Callout icons: pixel signs for Info, Question, Warning and Danger/Error
- File list: a pixel folder before each folder and a page before each file
- Settings: a raised frame around the whole window; each group in the left list is a group box with its name set into the top line, and each item is a raised button (the open one pressed in and navy)
- Toolbar icons (file list buttons, back/forward, note actions, new tab, sidebar toggles): flat until pointed at, then raised; pressed when clicked or switched on
- Vault bar (bottom left): an etched strip, with the vault name as a raised button and flat help and settings buttons
- Progress bars: navy blocks in a sunken track
- Disabled buttons: greyed text with an engraved edge

**Added: plugins**
- Editing Toolbar: a silver toolbar whose buttons pop up when pointed at, with raised dropdown menus
- Spaced Repetition: review buttons and labels in the theme's title bar colours, with bevels; the card is a white page, and answers and counts are readable
- Git: readable status letters, and panel buttons that pop up when pointed at
- File Explorer Note Count: each folder's count in a small sunken box
- Better Word Count: square sunken section counts, and etched boxes in its settings
- Dragger: a square grab handle that becomes a raised button when pointed at, and a navy drop line

**Changed**
- Hovering any raised button, toggle or settings item tints it teal, matching the file list
- Light mode hover is teal instead of navy-grey, matching dark mode
- The status bar is a full-width strip along the bottom of the window (desktop), so it no longer covers the end of a scrollbar
- Dark mode: links turn a slightly darker blue under the pointer
- Properties: the outline around a pointed-at or focused row is square

**Fixed**
- Settings: the close button sat on top of the scrollbar
- Dark mode: text that plugins colour with the accent colour was hard to read with some accent colours
- Phone: with Dragger installed, note text in editing view ran off the left edge of the screen

## 1.0.4

Plugin styling, more Bases styling and readability fixes, tested on Windows 11. Requires Obsidian 1.15 or newer.

**Added: plugins**
- Kanban: lanes are windows with a navy title bar, cards are raised panels
- Calendar: sunken page, raised buttons and today in navy (Dataview's calendar matches)
- Tasks: edit window, date pickers and result counts match the theme
- Dataview: sunken message boxes and square inline fields
- Omnisearch: navy selection and highlighted matches
- Admonition: boxes match your callouts, and title icons line up
- Linter: the preview panel has a silver header and sunken boxes
- Style Settings: silver section bars and a square, silver color picker
- Templater: suggestion lists match
- Hover Editor: square corners

**Added: Bases**
- Groups: silver raised bars, with sunken cells for group totals
- Footer: silver bar with sunken cells
- Cards: little windows with a navy title bar
- Rows: light navy tint on hover
- Toolbar: buttons press in while their menu is open, and the filter count is a small sunken box

**Changed**
- Headings 4 to 6 are blue, like headings 2 and 3
- The edit button on callout title bars is white in editing view
- Floating callouts sit full width in editing view, where text can't flow beside them
- Removed `:has()` from the theme

**Fixed**
- Bases: checked boxes in the Properties menu had no tick
- Bases: icons on the highlighted menu row were black on navy in light mode
- Bases: Sort and Filter boxes were rounded
- Bases: hidden property names in the Properties menu were too faint
- Dark mode: empty checkboxes nearly disappeared in notes, properties and Bases
- Dark mode: links were too dark on hover
- Dark mode: code operators and tags were too dark
- Dark mode: the keyboard focus line on default buttons was hard to see
- Delete dialog warning was too pale in light mode
- Red Delete in the right-click menu was hard to read
- File type labels (BASE, CANVAS) were too faint on unselected files
- File names above Canvas cards were too faint in dark mode
- The slash in the note's path was too faint
- Dialogs without a title: the close button covered the first field
- Sidebar tabs were wider than Obsidian's and could run under the window buttons on Windows
- Kanban: the Note template dropdown in board settings was unstyled
- Tasks: settings button poked out of the title bar, and the bottom of the window was white
- Phone: calendars and the Tasks date pickers were cut off

## 1.0.3

Fixes and additions, now tested on Windows 11. Requires Obsidian 1.15 or newer.

**Added**
- Bases: raised headers and `border=1` cells
- Canvas cards as small windows, with bevelled controls
- Notices, tooltips, settings and new tab page restyled to match
- Pixel icons for `[/]` `[-]` `[>]` `[<]` `[!]` `[?]` `[*]` `[i]` checkboxes
- Maroon failure and bug callouts; callout aliases get their type's color
- Bevelled `<kbd>` keys

**Fixed**
- Page preview title bar ran down the side instead of across the top
- Unreadable text on selected items, unselected tabs and section previews
- Dark mode callouts looked washed out
- Light mode code colors were too pale
- Keyboard focus was invisible on buttons and text fields
- Editing view tags, highlights, code blocks and H2 rules didn't match reading view
- Uneven property fields, and rounded tags
- Dialog close button poked out of the title bar
- Delete looked the same as Cancel
- Embed open icon was nearly invisible in dark mode
- Phone and tablet: table borders stretched past the table
- Phone: editing view margins didn't match reading view
- Table headers turned white on hover

## 1.0.2

A cleanup release. Nothing should look different.

- Removed all 66 `!important` declarations (across 36 rules) and replaced them with stronger selectors. The theme now uses no `!important`.
- Removed 3 `text-decoration` lines flagged by the review. Link underlines now use Obsidian's own link variables.
- Tidied the comments in `theme.css` to match.

If one of your CSS snippets needs to override the theme and doesn't take effect, add `!important` to that line in your snippet.

## 1.0.1

First release of Classic-Web: an oldschool web page look for Obsidian, with light and dark modes and built-in iPhone and iPad styling.
