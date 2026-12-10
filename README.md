<p align="center">
  <a href="README.md"><img alt="English" src="https://img.shields.io/badge/lang-English-2F5D62?style=for-the-badge"></a>
  <a href="README.pt-BR.md"><img alt="Português" src="https://img.shields.io/badge/idioma-Português%20(Brasil)-7B1E3A?style=for-the-badge"></a>
</p>

<p align="center"><img src="docs/img/banner.png" alt="Novel Shelf: resume where you left off, listen and translate" width="100%"></p>

# Novel Shelf

**A personal shelf for the books you read on the web and in EPUB files, for Android.**

Novel Shelf keeps track of every book you are reading on websites or from your own EPUB files.
It opens each book exactly where you stopped, reads it aloud with your phone's voice, translates it, and
keeps your library organized in tabs and collections. It works like a bookmark manager with a built-in reader.
It does not host or distribute any book.

<p align="center"><img src="docs/img/how-it-works.svg" alt="How it works: the website hosts the content, the app opens it like a browser and keeps only a bookmark on your phone" width="760"></p>

## Features

### A shelf of covers
<p align="center"><img src="docs/img/shelf.svg" alt="The shelf: a grid of covers with tabs on top" width="700"></p>

- **Only covers.** The title and cover are picked up automatically when you add a link.
- **Tabs** filter the shelf: All, Reading, Want to read, Finished, **EPUB** (imported files) and **Sites**.
  You can create your own shelves and choose which tabs appear.
- **Pencil (✎)** edits the layout: order (Name A–Z by default, Z–A, last read, recently added, rating or
  **Custom**), cover size and tabs.
- **Hold a book** for its menu: mark as finished, move to another shelf, new-chapter alerts, history, edit
  (custom cover, description, rating), add to a collection, remove.

### Collections and your own order
<p align="center"><img src="docs/img/collections.svg" alt="Drag a book onto another to create a collection, drag to a side to reorder" width="740"></p>

- **Drag a book onto another** to create a collection, for example all the volumes of a series.
  The app suggests a name and sorts the volumes by the number in their titles.
- **Drag a book to the side of another** to put it in the order you want. The shelf switches to **Custom** order
  automatically. Inside a collection this lets you place extras and side stories wherever you like.
- Collection menu: continue reading, add books, sort volumes by number again, rename, move, ungroup.

### Reading, listening and translating
<p align="center"><img src="docs/img/reader.svg" alt="The reader with the reading panel open" width="700"></p>

- **Where you stopped:** the link and the position on the page are saved on every chapter and when you leave.
- **Tap the middle of the screen** for the reading panel: text size, theme (original, dark, sepia), font,
  spacing, margins, save offline, mark as finished.
- **Read aloud** with the phone's own text-to-speech voice. It follows the paragraph and moves on to the next
  chapter by itself.
- **Translation:** choose the translator: Google Translate (default), **on-device (ML Kit)**, free and offline
  after the language is downloaded once, or **DeepL, Microsoft Translator, Google Cloud Translation or
  LibreTranslate** with your own API key (all have a free monthly quota). Translations are kept on the phone so
  the quota is not spent again when you reopen a chapter.
- **Glossary:** character, place and skill names are kept untranslated, or replaced by the spelling you choose.
  The app can **detect the names automatically** (free, on the phone), and a glossary made in one volume applies
  to the **whole collection**. EPUB books are translated on the phone by default.
- **EPUB:** import your own EPUB files and read them with the same tools.

### Staying up to date
- **New chapters:** for the books you choose, the app checks for new chapters and sends a notification.
- **App updates:** when the app opens, it checks for a new version, downloads it and asks to install it.
- **Backup:** export and import your library as a file, or connect your Google account for an automatic
  backup in **your own Google Drive** (every 6 h, 12 h, day or week): sites, imported EPUB info, where you
  stopped, notes, ratings, glossaries and settings.

## Legal notice: an index, not a host

Novel Shelf is a **reading tool and index**, comparable to a web browser with bookmarks. It is designed so
that it never copies, hosts or distributes copyrighted works:

- **No content is hosted or distributed.** The app has no server, catalog or content of its own. It contains
  no books, chapters, covers or links to any particular site, and it does not suggest where to find works.
- **The user chooses every source.** Each book is a link that the user adds, or an EPUB file that the user
  already has. Pages are loaded directly from the website the user opened, the same way a browser loads them.
- **Only personal data is stored, on the user's own device:** the link, the reading position, notes, glossary
  entries and settings. Offline copies, translations and speech are generated on the phone for the user's
  personal reading and are not shared with anyone by the app.
- **No affiliation.** The app is not affiliated with, endorsed by, or responsible for any website that a user
  chooses to open. Trademarks and works belong to their respective owners.
- **The user is responsible** for making sure that the sites they visit and the files they import are legal
  in their country, and for respecting the terms of those sites. Please support authors and official releases.
- **Rights holders:** if you believe the app itself infringes your rights, please open an issue in this
  repository. Because the app hosts no content, requests about a specific work should be sent to the website
  that publishes it.

*This notice describes how the app works. It is not legal advice and does not replace advice from a lawyer.*

## Installing

Download the latest `Novel-Shelf-X.Y.apk` from the **Releases** page and open it on your Android phone
(Android 7.0 or newer). Later versions are offered by the app itself.

## Feedback

This repository holds the public releases, the documentation and the place for ideas and bug reports.
Use **Issues** to suggest a feature or report a problem (the app has buttons for both in Settings).
