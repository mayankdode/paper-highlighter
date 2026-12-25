# Paper Highlighter

A browser app for reading and marking up research papers, whether their text is selectable, scanned, or a mix of both. Everything runs in the browser: no server, no account, and your PDFs never leave your computer.

**Live:** https://paper-highlighter.netlify.app

## Features

- **Smart highlighter** – drag across words and the highlight snaps to the lines; drag over a scan or figure and it paints like a marker.
- **Text highlighter, marker and area box** for selectable text, scanned pages and regions.
- **Search** the whole paper, including words split across lines, and highlight every match in one step.
- **Links and citations** – hover over a citation, figure or section link to preview its target, click to jump, and go back to where you were.
- **Sidebar** – the paper's contents (or headings found in its text), page previews, and a list of every highlight and note that can be filtered and copied as Markdown.
- **Colour names** – give each highlight colour a meaning, such as “key claim”.
- **Pen** for freehand drawing, with natural, smoothed strokes, plus lines, arrows and shapes that stay selected after drawing so they can be moved, resized or rotated. A hand-drawn style gives them a sketched look.
- **Fills** – any closed shape, or a freehand loop whose ends meet, can take a fill colour with its own opacity, solid or hatched.
- **Flexible arrows** – drag a path or click point to point; drag the handles to bend any line or arrow.
- **Groups and order** – group drawings to move, resize and rotate them as one, bring them to the front or send them to the back, and copy them between pages.
- **Text notes** with rich text (bold, italic and underline on any words), 10 fonts, fills, rounded corners, borders and shadows.
- **Images** – drop, paste or insert images onto any page; move and resize them.
- **Pages** – insert blank pages anywhere or delete pages.
- **Eraser** – remove whole marks, or brush away just part of one.
- **Select tool** to select and copy text from the paper.
- **Export PDF** – marks are drawn into the PDF, and the file also carries the original paper plus the annotation data, so opening the export in the app again makes every mark editable.
- **Remembers your work** – papers, marks, inserted images and preferences are kept in the browser (IndexedDB), with undo and redo. A paper is recognised by a hash of its contents, and note text is saved as you type.
- **Protected PDFs** – PDFs with an owner password can be exported as page images with your marks on top.
- Light and dark mode, keyboard shortcuts for every tool.

## Keyboard shortcuts

| Key | Action |
| --- | --- |
| `A` | Select and copy |
| `V` | Smart highlighter |
| `T` | Text highlighter |
| `M` | Marker |
| `B` | Area box |
| `P` | Pen (press again to switch freehand / shapes) |
| `N` | Text note |
| `I` | Insert image |
| `E` | Eraser (press again to switch whole / brush) |
| `S` | Sidebar: contents, pages and marks |
| `Ctrl/Cmd+F` | Search the paper |
| `Alt+←` | Back after a jump |
| `Ctrl/Cmd+D` | Duplicate the selected drawing or image |
| `Ctrl/Cmd+A` | Select every drawing on the page (with the pen active or a drawing selected) |
| `Ctrl/Cmd+C / X / V` | Copy, cut and paste drawings |
| `Ctrl/Cmd+G`, `Ctrl/Cmd+Shift+G` | Group / ungroup drawings |
| `Ctrl/Cmd+]`, `Ctrl/Cmd+[` | Bring to front / send to back |
| `?` | Show all shortcuts |
| `1`–`9` | Highlight colours |
| `[` `]` | Opacity down / up |
| `Ctrl/Cmd+Z`, `Ctrl/Cmd+Shift+Z` | Undo / redo |
| `Ctrl/Cmd+S` | Export PDF |
| `Ctrl/Cmd+B / I / U` | Style selected words in a note |

## Run locally

It's a static site. Serve the folder with any web server (opening `index.html` from disk works too, but exporting notes in the added fonts needs a server so the font files can be fetched):

```sh
python3 -m http.server 8000
# then open http://localhost:8000
```

## Deploy

Any static host works. On Netlify, drag the folder onto https://app.netlify.com/drop, or connect this repository with no build command and the publish directory set to the repository root.

## Project layout

```
index.html   the whole app: markup, styles and script
fonts/       note fonts (TTF), used on screen and embedded into exported PDFs
```

## Built with

Libraries load from jsDelivr's npm mirror, pinned to exact versions; the script tags carry integrity hashes. pdf-lib and fontkit load after a paper opens or when you export.

- [PDF.js](https://mozilla.github.io/pdf.js/) (Apache-2.0) for rendering pages and the text layer
- [pdf-lib](https://pdf-lib.js.org/) (MIT) and [@pdf-lib/fontkit](https://github.com/Hopding/fontkit) (MIT) for writing the exported PDF
- [Lucide](https://lucide.dev/) icons (ISC)
- [Instrument Sans](https://fonts.google.com/specimen/Instrument+Sans) for the interface
- Note fonts from Google Fonts, all under the SIL Open Font License 1.1: Inter, Nunito, Atkinson Hyperlegible, IBM Plex Sans, Lora, Literata, JetBrains Mono
