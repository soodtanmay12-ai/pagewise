# Pagewise · Reading Room v8.2.0

Pagewise is a local-first reading PWA for PDF books, book-wide journals, and Apple Pencil annotations. The application UI, CSS, JavaScript, and a developer-only handover are embedded in `index.html`. The PWA also needs its manifest, service worker, icons, and bundled PDF.js files.

## New in 8.2.0

- **The Pencil is always a pen.** With the tools closed, anything the Pencil touches is written, over printed text too. Select text with a finger.
- **Double tap for the eraser.** Pencil or finger. Double tap again for the pen. A brief "Eraser" or "Pen" confirms it.
- **The eraser rubs out as it moves**, in books and journals.
- **Tools open only from Mark.** In full screen, tap the middle of the page once, then Mark. Hide tools takes you back to the bare page.
- **Cleaner full screen.** The Tools button at the top and the side arrows are gone. Turn pages by tapping the edge or swiping.
- Just after writing, wait a second or two before tapping near the same spot, so a resting hand is not mistaken for a tap.

## New in 8.1.2

Reader fixes, mostly for full screen with the tools hidden.

- **Resting your hand no longer deadens the buttons.** Tools, the side arrows and the toolbar respond while your palm is on the glass.
- **Page turns after writing.** A quick tap at the edge turns the page even just after a Pencil stroke.
- **Pointer and Define** no longer block swiping between pages (with Finger off).
- **Back** (the system gesture) leaves full screen first and keeps the book open.
- **No surprise eraser** from writing a colon or dots right after a word.
- **Writing while the page redraws** (just after showing or hiding tools) stays where you drew it.
- **Two-finger tap** still undoes, and now says "Stroke undone" when the tools are hidden. It can be turned off in Settings.

## New in 8.1.1

- **Full page and Hide tools work again.** Both had been broken since 8.0.0. In Mark mode, tap Full page, then Hide tools, and keep writing or erasing; tap Tools at the top to change tool. That button now also responds to a finger straight after Pencil writing.
- **More menu readable** in the writing tools.
- **Text selection fixed.** The highlight now sits on the words you touch, across the whole line.
- **Sentence bookmarks.** Touch and hold a sentence while reading. They are listed in Contents > Bookmarks. Not available on scanned pages without text.
- **New look.** A quiet leather-book theme: fine-grain espresso leather with fine saddle stitching, a ribbon on the book in hand, ivory pages, flat ivory writing tools, light and dark. New app icon: on iPad, remove Pagewise from the Home Screen and add it again to see it. Export a backup first, as removing it can clear its stored books.
- **Upload the whole package**, including the new `vendor/theme` and `vendor/fonts` folders and the changed `vendor/pdfjs/pdf.worker.mjs`.

## New in 8.0.0

- **Same features, less clutter.** One checklist on Today, one bar in the reader, grouped Settings, foldable Plan pages.
- **Page turns.** Tap the left or right quarter of the page, or swipe. Taps no longer die after a stray palm contact, and a stalled page reopens on the next tap.
- **Back to the book.** A journal opened while reading has a "Book · p. N" button that returns to the same page.
- **Where things moved.** Focus, study steps, summary and finish session are under the clock button in the reader. Bookmarks are inside Contents. Core reads are toggled from a book's ⋯ menu. Your weekly chart and heatmap are on the Time tab.
- **New look.** New icons, switches and bottom sheets.

## New in 7.9.0

- **Time tab.** Time today, this week, this month and all time; by day, week or month; by book; by time of day; and each sitting.
- **Per page.** Open a book in the Time tab (or its menu, "Time per page") for a map of every page and the time spent on it.
- **All interaction.** Reading, marking, the book's journal, its AI summary, and look-ups and recall boxes are counted separately. Today's goal and streak still use reading and marking only.
- **What is new data.** Page, sitting and time-of-day figures start from this update. Earlier days keep their totals.
- **How it counts.** Only while Pagewise is on screen and you have touched it within the idle limit (Settings, 2 minutes by default).

## New in 7.8.0

- **Free AI summaries.** AI summary now uses Google Gemini's free tier by default. Make a key at aistudio.google.com (no card), and paste it the first time you make a summary.
- **Free has limits.** Google caps requests per minute and per day, and each section is one request. When the day's requests run out, Resume later or switch model; finished sections are kept.
- **Free is not private.** Google uses free-tier text and replies to improve its products, and human reviewers may read them.
- Claude models remain as a paid option. Explain still uses your Anthropic key.

## New in 7.7.0

- **AI summary**: a condensed edition of a book, section by section, in the book's own order, voice and terms. Open it from the book's menu (**AI summary**) or **Summary** under the clock button in the reader.
- **Choose the length**: Glance (3%), Brief (7%), Standard (12%), Detailed (20%), or any value from 2% to 30%. Summaries of different lengths are kept side by side.
- **Back to the source**: every paragraph carries a page link into the PDF. Quoted phrases and numbers are matched against those pages and anything not found is flagged. This does not verify every sentence.
- **Choose what goes in**: chapters come from the PDF's contents list or chapter headings; index, references and similar are left out by default.
- **Stop and resume**: each section is saved as it finishes. Keep Pagewise open while it works.
- **Finished by summary** moves a book to Finished and says so on the Plan.
- Needs your own API key (see 7.8.0 for the free one). The text of the sections you choose is sent to the provider of the model you pick. Scanned PDFs without text cannot be summarised.
- Summaries are saved on the device and included in backups.

## New in 7.6.0

- **The Pencil writes straight away.** No need to press Mark first.
- **Double-tap the Pencil tip** on one spot to switch to the eraser and back. The Pencil's side double-tap is not passed to web apps by iPadOS.
- **Fingers turn pages** while marking: swipe, or tap the left or right edge.
- **Smaller toolbar:** tools, colours, undo and redo in one place; the rest under ⋯.
- Fixed: writing just after a page turn could save ink to the wrong page.

## New in 7.5.0

- **Palm rejection** in Mark mode and in journals. With a Pencil, a resting hand no longer draws, undoes, hides tools or presses buttons. Journals take a finger only when Finger is on.
- **Hidden tools come back** with the Tools button at the top of the page.
- **Several core books** at once, shown at the top of the Library.
- **100% read moves to Finished** by itself. Set it to Core again to reread.
- **Words to learn** on the front page, with meanings and a Test me mode.
- **Today's protocol**: the plan's rhythm as a checklist that ticks itself, and a Study button in the reader with the steps for that book.

## New in 7.4.0

- **Plan tab.** The reading order (workbook, 21 primary books, 30 secondary books), every book on the reading list with where it came from and why, videos and courses, and the whole guide.
- **Novels tab.** The 7-book novel track, matched to your plan books with one question each, and the 14-book general novel shelf with length, heads-up and what was checked.
- **Books are recognised.** Import a PDF in any order and Pagewise links it to the plan by title and author. If unsure, it asks. You can also link or unlink by hand.
- **The plan's suggestions are features.** Exposure ladder, Live Three if-then plans, bedtime log, recall cards on day 1, 7, 30 and 90, evidence file, weekly and 4-week reviews, social skill of the week, health checklist, calendar reminders.
- Plan data is included in backups.
- Note: the reading plan is part of the app's source, so on a public GitHub Pages site anyone can read it. What you write in the app stays on your device.

## New in 7.3.7

- **Manual update button.** Settings & backup now has an **App update** row. **Check for update** asks the browser for a new version right now, downloads it, installs it and reloads Pagewise. It no longer waits for the next launch. If it says you are up to date but you just published a change, use **Force reload**: it clears only Pagewise's offline app copy and its service worker, then reloads from the network. Your books, notes and marks are not touched. Both need a connection. For either to see a release, `sw.js` must change in that release (its `VERSION` is bumped).
- **Working `sw.js` restored.** The 7.3.5 and 7.3.6 packages shipped `sw.js` as an empty file, so the app had no offline cache and could never detect an update. 7.3.7 includes a complete one. Upload it with the rest.

## New in 7.3.6

- **Dictionary now works in Mark mode.** While marking, your pen sits on top of the page text, so words could not be selected. There is now a **Define** tool in the mark dock: tap any word and the Meaning popup opens, fitted to its sentence, with Catch available. With Finger drawing off, you can also long-press a word with your finger while any tool is active. This works even when Selectable text is off. Drawing, highlighting and the pointer are unchanged.

## New in 7.3.5

- **Frosted-glass finish, visual only.** Surfaces that float over the page now share one glass treatment: frosted blur, a hairline edge and a thin top highlight. That covers the reader header and footer, the Reading comfort and notes panels, the word popup and its chips, toasts and dialogs. The tool dock is a lighter raised pane on the frosted footer, buttons gain a fine highlight edge, and Mark gets a soft sheen. Nothing moved or resized. It falls back to near-opaque surfaces if blur is unavailable or Reduce Transparency is on. To revert, delete the `<style id="glass-layer">` block in `index.html`.

## New in 7.3.4

- **Pointer trail rebuilt on the GoodNotes model.** GoodNotes' Trail is a smooth glowing line that stays glued to the pen tip, follows the exact path you moved, and shrinks away from the tail after about a second. Ours now does the same: the line passes through your real pen samples (before, it cut corners), uses each sample's real timing, tapers smoothly instead of in steps, and the predicted lead is clamped so it cannot swing off the path. Headless test: centerline within the line's own half-width of the true path, sharp corners hit exactly, about 0.6 ms per frame.

## New in 7.3.3

- **Pointer latency fixed.** The laser trail did far too much work per frame (re-measuring the page on every pointer event, about 84 stroked segments and three large composites per frame). It now caches geometry, draws far less, and uses Apple Pencil prediction so the dot leads the pen. In a headless Chromium test at 2x resolution, per-frame cost fell from about 67 ms to about 1 ms. Real iPad feel still needs your check.

## New in 7.3.2

- Fixed: with a pen, highlighter or pointer chosen and the tools hidden, you could not turn the page. Two small arrows now appear at the screen edges in that state (swipe and edge taps stay off while writing so they cannot cause stray page turns).

## New in 7.3.1

- Fixed: Meaning now uses the sentence to pick the best sense (7.3.0 shipped with this step disconnected). It says "Best guess" and opens Other meanings when the evidence is weak.

## New in 7.3.0

- **Much bigger dictionary** (offline): WordNet 3.0 plus about 125,000 extra headwords and senses from Wordset (modern and literary words, CC BY-SA 4.0) and Webster's 1913 (archaic and literary, public domain), plus irregular forms (ran, children, bought) and archaic words (thee, doth, hitherto). See `vendor/dict/EXTRA-LICENSE.txt`.
- **Meaning that fits the sentence**: Meaning now reads the sentence around the word and shows the sense that fits best (word-overlap, part-of-speech cue and sense order), then Other meanings. This is a heuristic, so it says "Best guess" when unsure.
- **Explain (optional, off by default)**: in Settings, add your own Anthropic API key. Tap Explain in the Meaning box for what the word means in this sentence and a plain-English reading of the sentence. Only that sentence and the book title go to Anthropic, only when you tap Explain. The key stays on this device and is not in backups. Without it, everything else works offline.

## New in 7.2.1

- **Instant meaning**: select a word and tap **Meaning** for a small box with the dictionary definition right by the word, so you keep the thread of the text. Looking up saves nothing. Tap **Catch** in the box (or the chip) if you want the word for later review. **More** opens the full dictionary.

## New in 7.2

- **Word Catcher**: turn on word selection, select a word while reading and tap **Catch**. It saves the word, its sentence and the page, and nothing opens mid-page.
- **Built-in dictionary** (WordNet 3.0, works offline). After the session, define each word in your own words first, then check the dictionary. Greek and Latin root chips suggest a link.
- **Review** shows the sentence with the word blanked out, on the existing 1/3/7/14-day schedule. **Use one word a day**: say it or write it.
- **Calm limits**: up to 3 new words a day. Extra words wait quietly for tomorrow, with no counters.
- Word bank, dictionary lookup (Quick find: type any word), and words survive removing a book. They are included in backups.
- WordNet licence: `vendor/dict/WORDNET-LICENSE.txt`.

## New in 7.1

- **More refined elements**: a fine paper-grain texture, a gradient brand mark and buttons, a segmented library filter, custom checkboxes and dropdown arrows, lit book covers, richer progress bars and keycaps.
- **Sidebar backup status**: the privacy card now shows when you last confirmed a backup and turns amber when it is missing or over a week old. Tap it to export or open Settings.
- **Smarter Quick find**: with nothing typed, it suggests what to do next (continue your core book, resurface due ideas, back up).
- **Time-aware Today greeting** and a **Library hero that takes its tint from your core book's cover**.

## New in 7.0

- **Premium polish across the whole app**: sentence-case labels instead of tracked capitals, larger and more legible small text, one consistent radius and shadow system, a cleaner sidebar with a clear active marker, roomier 40-46px touch targets, library cards where the full title sits above the progress bar, settings controls that no longer truncate, a quieter focus ring, and reduced-motion support. Light and dark themes both updated. No behaviour changes.
- Removed a stray dark frame that appeared around the page after switching views.

## New in 6.9.5

- **Nothing left on screen when tools are hidden**: the small Tools pill is gone. In Full page with Mark on, tap **Hide tools** in the panel; **tap the page with three fingers** to bring the tools back (or press **T** on a keyboard). Three fingers again hides them. Two-finger tap (undo) and finger double-tap (eraser) work as before.

## New in 6.9.4

- **Cleaner Today page**: one clear column on iPad and phone (two on wide screens), a proper Next up card, even spacing between cards, the reading tip right under it, Feelings and Social side by side, and a full-width 12-week activity grid.

## New in 6.9.3

- **Pointer trail**: a thinner, cleaner line with a softer, lighter glow.
- **Hide tools**: in Full page with Mark on, a **Hide tools** button sits in the tools panel. After hiding, tap **Tools** at the bottom to bring the panel back.

## New in 6.9.2

- **Pointer trail**: now one smooth, continuous ribbon that tapers to a point (it was drawn in pieces and looked like a railway track).
- **Full page + Mark together**: turn on Full page and keep marking. The tools dock stays; tap **Hide tools** to give the page the whole screen and **Tools** to bring it back. Pointer, Highlighter and pen all work in Full page.

## New in 6.9.1

- **Progress saves reliably**: a failed save is retried (including after iPad Safari drops its storage connection), a cover problem can no longer stop reading progress from saving, and the message now names the error.
- **Covers stay**: a new book keeps its cover after reload, a one-off display glitch no longer erases a saved cover, and any missing cover is rebuilt from the book's first page when the app starts.

## New in 6.9

- **Pointer tool**: show your place without marking the page, in journals and when marking up a book. Choose **Trail** (a continuous line that fades behind the pen) or **Dot** (a plain dot that follows the pen). Pick its colour with the swatches and its size with the slider; nothing is saved to the page.

## New in 6.8

- **Self-healing covers**: a cover is checked when it is made, and if one ever fails to display, Pagewise drops it and quietly rebuilds it from the book's first page.

## New in 6.7

- **Book covers stay**: the cover is now saved as plain image text instead of a binary file, so it no longer disappears after the first reload on iPad. Covers saved by earlier versions are converted automatically; one that cannot be recovered is rebuilt the next time you open that book.

## New in 6.6

- **No flash between pages**: each page is prepared off-screen and swapped in at once, so the previous page stays until the next one is ready (most noticeable in night mode and on image-heavy books).
- **Instant page turns**: the next page is prepared in the background while you read, and recent pages are kept, so turning forward or back is immediate.
- **Calmer layout changes**: rotating the iPad re-renders the page once; small changes such as Safari's toolbar collapsing no longer redraw it.
- **Faster repeat search**: the first search in a book reads its text once; later searches are near-instant.
- **Lighter opening of large PDFs**: the file is no longer duplicated in memory while it opens.
- **Keyboard**: Home and End jump to the first and last page; the slider shows the percent while you drag.

Testing for 6.6 used headless Chromium with a 300-page synthetic book. Please validate feel on your iPad.

## New in 6.5

- **Smoother pen**: journal writing now uses every Pencil sample the iPad reports, predicts the pen tip, paints once per frame, and keeps finished ink in a cached layer so a full page no longer slows writing down. Saving waits for a pause instead of running after every stroke.
- **Pencil**: the pencil nib is a continuous graphite line again (it had rendered as a faint dotted trail). Reader marks share it.
- **Journal full screen** now works, and also asks the browser to hide its own chrome. Escape or the same button exits.
- **Reader footer**: Full page and Mark no longer overlap the next-page arrow on iPad portrait or smaller landscape widths.
- **Journal usability**: undo and redo dim when there is nothing to do; Next becomes "New page +" on the last page (and rests on an empty last page); the placeholder hides once the page has content; on iPad portrait the page strip sits under a wider paper; turning Finger off no longer lets the page scroll under the Pencil; rotating the iPad or entering full screen keeps unsaved strokes.
- **Pencil quick switch**: apps on the web cannot receive the Apple Pencil's own double-tap, so tap twice with a finger of your other hand while you write to switch between eraser and your tool (or choose previous tool, undo, or off). A two-finger tap undoes. Both are customisable in Settings, work in journals and page marks, and E on a keyboard does the same eraser toggle.

Testing for 6.5 used headless Chromium with a synthetic PDF and synthetic pen events at iPad, phone and landscape sizes. Please validate feel on your iPad with Apple Pencil.

## New in 6.4

- **iPad portrait reader**: the page slider, page count, Full page, and Mark controls reflow onto separate rows so they no longer collide.
- **Book journal**: added a full-screen writing mode that hides the shelf and page-list chrome, enlarges the paper, and exits with Escape or the same control.
- **Apple Pencil**: drawing no longer depends on finger mode when Safari reports a Pencil as a narrow, pressure-bearing touch pointer; drawing tools suppress page-panning gestures on the paper, and graphite strokes are darker.

## New in 6.2

- **Reader**: quieter, Kindle/Apple Books-style chrome, a true warm paperwhite page tone, a thinner progress bar, and a tidier floating Mark dock.
- **Journal**: GoodNotes-style floating toolbar, a desk behind a larger paper, and a cleaner page sidebar.

## New in 6.1

- **Understanding checks**: while you read, a gentle card appears at randomly timed moments asking you to explain what you just read. Answer I get it, Not sure · re-read, or Write it. Change how often (or turn it off) in Settings. Counts are kept per day.

## New in 6.0

- **Quick find** (Ctrl/Cmd+K, or the search button): jump to any book, journal or command.
- **Calmer interface**: refreshed rail and bottom navigation, simpler reader header and footer, a Mark dock that wraps instead of scrolling, and tuned iPad, phone and dark-mode layouts.
- **Smarter Today**: next-up card, 7-day rhythm chart, 12-week heatmap, pace estimates and finish-session stats.
- **Ink colours** in the reader and journals, go-to-page, and finer zoom steps.
- **Safer**: back button works as expected, in-app confirmations, backup reminder only when it matters, offline-first service worker with a timeout, separate maskable icons, and shortcuts to Today and Journals.
- Fixes: Aa panel crash, reader close state, session summary newline and notes-cache bug, recall pause, keystroke writes, library search churn.

All v6.0 testing used headless Chromium with a synthetic PDF. Please validate on your iPad with Apple Pencil.

## Publish on GitHub Pages

1. Put the **contents** of this folder at the repository root so `index.html` is at the root.
2. In GitHub, open **Settings → Pages** and publish from the main branch and `/ (root)`.
3. Open the HTTPS site in Safari on iPad, then choose **Share → Add to Home Screen**.
4. Import PDFs from Files. Pagewise stores data in that browser on that device.

The service worker caches the app shell and local PDF.js files after the first online load. Updates wait for your choice (Settings & backup > App update > Check for update); activating one reloads open Pagewise tabs together so the PDF.js library and worker stay paired. HTTPS is required for installation and offline support.

## Reading and journals

- Add PDFs, try a short audition, and choose a core book when you are ready.
- Each book has one shared, paged journal. Typed writing and journal Pencil strokes stay together on the same journal pages. Templates, bookmarks, editable strokes, undo/redo, and autosave are included.
- PDF-page Pencil marks, underlines, and highlights stay attached to their PDF pages. They do not appear in journal exports. Full library backups preserve both the PDF files and their page annotations.
- **Export journal** creates shareable HTML pages combining typed writing and Pencil strokes from the journal. It does not include PDF-page annotations.
- Reader appearance offers Original, White, Paperwhite, Warm, and Night tones, plus brightness, warmth, page fit, and optional text selection. Full-page mode uses the available screen area. PDF text search scans the book locally, reports matching pages, jumps to a result, and briefly highlights matching text. Scanned pages without embedded text need OCR, which is not included. Fixed-layout PDFs do not reflow like EPUB books.
- App dark mode is independent from page tone. Pencil ink changes for contrast; highlighter remains yellow.
- Reading sessions can carry a book-wide focus question and next-time cue. Finish session opens a voluntary recall and reflection form saved to the book journal. Due ideas can be deferred for 24 hours.
- Today includes active-reading estimates, recall, reflection, feelings check-ins, and a small social-practice prompt.

## Backups and storage

Use **Settings & backup → Export** for a compressed backup of books, journals, PDF-page annotations, review items, settings, progress, and daily logs. Export validates per-PDF SHA-256 digests, manifest counts and total PDF bytes, duplicate journal/review IDs, and a SHA-256 checksum over the complete uncompressed JSON payload. After export, confirm only if you have saved the downloaded file; the browser cannot verify its final destination. Compressed `.json.gz` backups can be restored from the file picker on iPad. Restore is a merge: records with matching IDs are replaced, while unrelated local books and dates stay. The app reports validated counts before it commits the restore in one IndexedDB transaction.

To keep iPad memory use bounded, backups have a 160 MB combined source-data limit, a 220 MB file limit, and a 256 MB expanded-data limit. Encoding is sequential to avoid holding multiple PDF conversions at once. Split a large library into smaller backups. Backups include PDFs and personal notes, are not encrypted, and should be stored privately.

Browser storage is origin-specific. Moving from an earlier app or `file://` to GitHub Pages creates a new origin; re-import PDFs or restore a backup there. The earlier v1 app had no backup exporter, so its old logs and notes cannot be transferred automatically.

## Technical details and limits

- The app entry is one HTML file with inline CSS and JavaScript. There are no remote app scripts, fonts, analytics, accounts, or upload endpoints.
- Mozilla PDF.js is bundled locally with its worker and supporting assets. See `vendor/pdfjs/LICENSE`.
- App data stays in browser IndexedDB. Version 5 stores PDF bytes separately from book metadata, so page turns and shelf changes do not rewrite PDF files. The migration is performed in the IndexedDB upgrade transaction; a failed upgrade rolls back. Notes are indexed by book and type, and historical strokes are loaded only for the open book journal. There is no cross-device sync or application-level encryption.
- OCR is not implemented. Native PDF.js text search and optional text selection are available for PDFs with embedded text; Pencil strokes are overlays and do not edit the PDF file. Duplicate PDF detection uses SHA-256 when the secure browser context provides Web Crypto.
- Browser storage limits vary. Export backups periodically. Reading metrics are per book and intentionally remain in the existing book details view. Apple Pencil latency, gestures, backup recovery, and Safari layout still need hands-on verification on the target iPad and iPadOS version.

## Static handover

`index.html` contains an inert `text/plain` developer handover (spec, rules, changelog). It holds no personal data. Keep personal PDFs and backups out of the repository.
