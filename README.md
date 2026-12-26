<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="images/icon-dark.png">
    <img src="images/icon-light.png" alt="Glint's icon: two eyes looking over a search bar" width="144">
  </picture>
</p>

<h1 align="center">Glint Search</h1>

<h3 align="center">Finding your files should be easy.</h3>

<p align="center">
  <b><a href="https://github.com/djekanovic/Glint-Search/releases/latest">Download for Windows 11</a></b>
  &nbsp;·&nbsp; <a href="https://glint.digitalovic.com">Website</a>
  &nbsp;·&nbsp; <a href="#what-it-does">What it does</a>
  &nbsp;·&nbsp; <a href="#compared-with-windows-explorer">Compared with Explorer</a>
  &nbsp;·&nbsp; <a href="#install">Install</a>
</p>

<a href="https://glint.digitalovic.com"><img src="images/film.webp" alt="Short film: Windows is still searching after 22 seconds; the left Ctrl key and Space open Glint, and the file is there while its name is being typed" width="100%"></a>

<p align="center"><a href="https://glint.digitalovic.com">Watch the whole film with sound, and try the search</a>, or <a href="glint-film.mp4?raw=true">get the film</a> (31 seconds, 9 MB)</p>

Press the left <kbd>Ctrl</kbd> key and <kbd>Space</kbd>, type a few letters, and the file is there. Glint knows the name of every file and folder on your drives, so there is no waiting while it looks through folders.

<p align="center">
  <img src="images/keys.jpg" alt="A keyboard with the left Ctrl key and Space in orange" width="49%">
  <img src="images/desk.jpg" alt="Glint open on a monitor, over a sunset wallpaper that shines through" width="49%">
</p>

## What it does

<img src="images/bar.jpg" alt="Close-up of the search bar with the word sunset, and the photo sunset over the bay.jpg right below it" width="100%">

### It has your file before you finish typing

The best match is on top, big enough to see what it is. More matches are below, and the buttons narrow them down to folders, images, video, audio, documents or code. Apps are in the list too.

<img src="images/found.jpg" alt="Searching for sunset: one card rises out of thousands of files, beside Glint's window with five matches" width="100%">

### Typos are fine

`recipt lisbon` still finds the receipts from Lisbon. The order of the words does not matter, and they may come from the name or from the folders above it.

<img src="images/typo.jpg" alt="Close-up of the search bar with the typo recipt lisbon" width="100%">

### Part of a name is enough

`4821` finds `IMG_4821.HEIC` and `DSC04821.JPG`. <kbd>Enter</kbd> opens the file.

<p align="center">
  <img src="images/digits.jpg" alt="Searching for 4821 finds three photos with that number in their names" width="49%">
  <img src="images/open.jpg" alt="Close-up of the Open button beside a photo" width="49%">
</p>

### Right-click for more

Open it, show it in its folder, copy its path, look at its properties, or move it to the Recycle Bin. All of that works from the keyboard too.

<img src="images/menu.jpg" alt="The right-click menu on an invoice: Open, Show in folder, Copy path, Properties, Move to Recycle Bin" width="100%">

### Dark or light, like your Windows

Glint follows the mode that Windows is in, and so does its icon. When it opens, the icon looks over the search bar, glances left and right, and blinks. What is behind the window shines through, blurred. If you prefer a plain background, switch that off in the settings.

<img src="images/look.jpg" alt="The same search in dark mode over a town at night, and in light mode over a lake" width="100%">

### And without any work for you

- **Always up to date.** New, renamed and deleted files show up in less than a second.
- **Quick after a restart.** The list is saved and only the changes are added.
- **Private.** Glint looks at names, not at what is inside files. Your searches and file names never leave your PC.
- **New versions.** Glint tells you when there is one, with a button that opens the download page. To find out, it only asks this GitHub page for the newest version number. You can turn it off in the settings.

## Compared with Windows Explorer

<img src="images/explorer.jpg" alt="Windows search for sunset after 22.4 seconds: two files found, still searching" width="100%">

The same six searches for the same files, in a folder that Windows does not index. For `sunset`, Explorer took 37.4 seconds and showed two of the five files.

<img src="images/graph.jpg" alt="Searching for sunset: Glint 0.004 seconds and 5 of 5 files, Windows search 37.4 seconds and 2 of 5 files" width="100%">

All six searches:

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/time-dark.png">
  <img src="images/time-light.png" alt="Bar chart of the time until each search was done, with the numbers from the table below" width="100%">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/found-dark.png">
  <img src="images/found-light.png" alt="Dot chart of the files each program found, with the numbers from the table below" width="100%">
</picture>

| Typed | Explorer | Explorer found | Glint | Glint found |
| --- | ---: | ---: | ---: | ---: |
| `invoice march` | 40.8 s | 18 of 18 | 0.022 s | 18 of 18 |
| `budget 2026` | 40.7 s | 4 of 4 | 0.022 s | 4 of 4 |
| `bakery logo` | 41.7 s | 4 of 4 | 0.022 s | 4 of 4 |
| `sunset` | 37.4 s | 2 of 5 | 0.004 s | 5 of 5 |
| `4821` | 40.4 s | 1 of 4 | 0.005 s | 4 of 4 |
| `recipt lisbon` (a typo) | 36.8 s | 0 of 3 | 0.22 s | 3 of 3 |

### How it was measured

On 25 December 2026, on one Windows 11 PC (Ryzen 7 9800X3D, SSD), with 5,000 made-up files in a folder outside Windows' search index. Explorer's time runs from opening the search until it stopped being busy, one run per search. Glint's time is the middle of nine runs, and it looked through all 8.2 million names on the PC, not only through that folder.

Folders that Windows does index are a different case: there Explorer answers much faster than here. As it comes, Windows indexes your Documents, Pictures, Music and Desktop folders and leaves out the rest.

## Install

1. Get [`Glint-0.1.1-windows-x64.zip`](https://github.com/djekanovic/Glint-Search/releases/download/v0.1.1/Glint-0.1.1-windows-x64.zip) from the [latest release](https://github.com/djekanovic/Glint-Search/releases/latest) and unzip it.
2. Open `Glint.exe` and press **Set up**. Windows asks for permission once, because only a service may read a drive's own list of files.

Glint is not signed yet, so Windows may warn you the first time: choose **More info**, then **Run anyway**. `SHA256SUMS.txt` in the release has the checksum of the file.

To update, do the same with the newer version and press **Update**.

## Good to know

- Made for Windows 11, 64-bit. Drives must use NTFS, as Windows drives normally do. Network drives and USB sticks with FAT or exFAT are left out.
- It searches names, not the text inside documents.
- Some code editors use <kbd>Ctrl</kbd>+<kbd>Space</kbd> themselves. The right <kbd>Ctrl</kbd> key still reaches them, and you can choose other keys for Glint in the settings.
- Glint is young, at version 0.1.1. If something is off, please [open an issue](https://github.com/djekanovic/Glint-Search/issues).

## License

Glint is free to use, at home and at work. You may share unchanged copies, but not sell them. See [LICENSE.txt](LICENSE.txt).

Glint is not open source at the moment. This repository holds the downloads, the documentation and the issue list.

It includes the [Inter](https://rsms.me/inter/) typeface (SIL Open Font License) and [Phosphor](https://phosphoricons.com) icons (MIT License). [THIRD-PARTY.txt](THIRD-PARTY.txt) lists the open source libraries it is built with.

The files in the pictures are made up. The pictures are scenes from the film; its Explorer window is drawn, with the times and results of the real search.

<img src="images/eyes.jpg" alt="The lamp is off, and only the eyes of the icon and the lights of the town are left" width="100%">
