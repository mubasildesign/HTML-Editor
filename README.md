# HTML editor

Edit a web page by clicking on it while the code updates beside it.

![HTML editor](cover.jpg)

**Free. No AI. No sign up. Runs in the browser.**

Try it: https://html-editor.mubasil.me

## Why it exists

Changing one line in an HTML page often means hunting through code. Page builders are easier, but they rewrite your file. This shows both sides together. Click the words on the page and only that part of the code changes.

## How it helps

| When you are | It helps you |
| --- | --- |
| Designers who know a little code | Edit by clicking, and see what changed in the code |
| Email and landing pages | Fix text, colours, links and pictures quickly |
| Learning HTML | Click something and see the code that makes it |
| Pages made by other tools | Clean up the output without breaking the rest |

## How to use it

1. Paste your HTML on the left, or open a file.
2. Click any part of the page on the right, then type to change the words.
3. Use the bar above the page for colour, size, bold, alignment, links and pictures.
4. Move, duplicate or delete the chosen part from the same bar.
5. Check the page at tablet and phone width.
6. Press **Preview** to run the scripts and links.
7. Press **Copy** or **Download** to take the updated HTML.

## What is inside

| Part | What it does |
| --- | --- |
| Two-way editing | Change either side and the other follows |
| Highlight | The code for the chosen part lights up |
| Swap picture | Puts a picture from your device inside the HTML |
| Widths | Full, tablet and phone |
| Undo | One history for both sides |

## Shortcuts

| Key | Action |
| --- | --- |
| Ctrl/Cmd + Z | Undo |
| Tab | Indent, in the code side |

## Your files and privacy

- Nothing you add is uploaded.
- Your code is saved in your own browser while you work. Download the file to keep it.
- The fonts load from Google Fonts. The code editor (CodeMirror) loads from jsDelivr.

## Good to know

- It edits one HTML file at a time. Pictures and styles in separate files need full web addresses to show.
- Scripts are off while you edit and run only in Preview.
- A swapped picture is stored inside the HTML, so large ones make the file heavy.

## How it works

The tool notes where each part of the page starts and ends in your code. When you edit the page, it changes only that stretch of text, so your spacing and comments stay as you wrote them.

The whole tool is one file, `index.html`, written in plain HTML, CSS and JavaScript. There is nothing to install or build.

## Run it on your computer

Open `index.html` in a browser.

## Put it online

1. Push these files to a Git repo, with `index.html` at the top.
2. In Cloudflare, open Workers & Pages and create a **Pages** project from the repo.
3. Leave the build command empty and set the output folder to `/`.
4. In the project's Custom domains, add `html-editor.mubasil.me`. If your DNS is somewhere else, also add a CNAME record there named `html-editor`, pointing to the `pages.dev` address.

For a different address, replace `html-editor.mubasil.me` in `index.html` and in this file.

## Files

| File | What it is |
| --- | --- |
| `index.html` | The whole tool |
| `cover.jpg` | The picture shown when the link is shared |
| `icon.svg`, `icon.png` | The icon |
| `THIRD-PARTY.txt` | Licence of the icons used inside |

Made by [Mubasil](https://mubasil.me).
