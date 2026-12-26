<p align="center">
  <img src="images/banner.jpg" alt="A monitor on a desk in the evening, showing the Glint icon: file search for Windows, as fast as you type" width="100%">
</p>

<p align="center">
  <b><a href="https://github.com/djekanovic/Glint-Search/releases/latest">Download</a></b>
  &nbsp;·&nbsp; <a href="#what-it-does">What it does</a>
  &nbsp;·&nbsp; <a href="#compared-with-windows-explorer">Compared with Explorer</a>
  &nbsp;·&nbsp; <a href="#install">Install</a>
</p>

Press the left <kbd>Ctrl</kbd> key and <kbd>Space</kbd>, type a few letters, and the file is there. Glint knows the name of every file and folder on your drives, so there is no waiting while it looks through folders.

<a href="glint-film.mp4?raw=true"><img src="images/preview.webp" alt="Scenes from the film: the left Ctrl key and Space, typing sunset, the right file among thousands, and a search with a typo" width="100%"></a>

<p align="center"><a href="glint-film.mp4?raw=true">Get the whole film with sound</a> (31 seconds, 9 MB)</p>

## What it does

<img src="images/search.jpg" alt="Searching for sunset: the best match on top, with more matches below" width="100%">

- **Any part of a name.** `4821` finds `DSC04821.JPG`, and `sunset` finds `LisbonSunset_final.mp4`.
- **Words in any order,** from the name or from the folders above it.
- **Small typos.** `recipt lisbon` still finds the receipts.
- **Filters** for folders, images, video, audio, documents and code.
- **Open, show in folder, copy the path,** from the keyboard or with a right click. Apps are in the list too.
- **Always up to date.** New, renamed and deleted files show up in less than a second.
- **Quick after a restart.** The list is saved and only the changes are added.
- **Private.** Glint looks at names, not at what is inside files. Your searches and file names never leave your PC.
- **New versions:** Glint tells you when there is one, with a button that opens the download page. To find out, it only asks this GitHub page for the newest version number. You can turn it off in the settings.

## Compared with Windows Explorer

The same six searches for the same files, in a folder that Windows does not index.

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

The files in the pictures are made up.
