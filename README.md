# Scan

An all-in-one scanner, PDF maker and file transfer for your phone and computer. Turn photos into PDFs, merge PDFs and photos in any page order, and send any file between your devices. Everything is stored in a private GitHub repository of yours, not on your phone, and you can open, download or delete it from either device.

## Set it up

You already know the routine from Flashcards. It takes about 5 minutes, and is easiest on a computer.

### 1. Put the app online
1. On GitHub, click **+ › New repository**. Name it `scanner`, choose **Public**, and click **Create repository**.
2. Click **uploading an existing file**, drag in all 13 files from this folder (the app, its two PDF tools and their licences, and the icons), and click **Commit changes**.
3. Go to **Settings › Pages**. Under **Build and deployment**, set **Source** to **Deploy from a branch**, choose **main** and **/(root)**, and click **Save**.
4. After a minute or two the app is at `https://yourname.github.io/scanner/`. On your iPhone, open it in Safari or Edge and tap **Share › Add to Home Screen**.

### 2. Make a private repository for your files
Click **+ › New repository**. Name it `scannerdata`, choose **Private**, tick **Add a README file**, and click **Create repository**.

### 3. Let your token open it
You can reuse your Flashcards token, which stays exactly the same:
1. Click your profile picture, then **Settings › Developer settings › Personal access tokens › Fine-grained tokens**, and click your Flashcards token.
2. Click **Edit**. Under **Repository access**, add `scannerdata` next to `flashcards-data`, then save.

(Or make a new token the same way as before: only `scannerdata`, with **Contents: Read and write**.)

### 4. Connect your phone and computer
Open the app on each device, type `yourname/scannerdata`, paste the token, and tap **Connect**.

## Using it

- **Make a PDF:** on your phone, use **Take photo**, **Photos** or **PDF** to add pages; on a computer, **Add photos** or **Add PDF**, or drop them on **Make a PDF**. In **Files**, **Add to PDF** adds a stored PDF or photo. Mix them freely.
- **Straighten a photo:** tap the corners button on a photo page. Scan finds the page's edges by itself (a light page on a darker background works best); drag any corner to adjust, with a magnifier under your finger. **Done** flattens it into a proper rectangle. **Whole photo** puts the original back.
- **Size:** choose **Normal**, **Smaller** or **Smallest** before making a PDF. Smallest is about a sixth of the size, which is handy for email.
- **Shrink:** big PDFs in **Files** get a **Shrink** button that saves a smaller copy next to the original. Its pages become pictures, so their text can't be selected.
- **Order the pages:** drag them. On a phone, press and hold a page, then drag. Tap a page’s number to move it to a set position. **↻** rotates a page and **✕** removes it.
- **Finish:** name it, tick **Document look** for crisp black-and-white photos, and tap **Make PDF**. **Clear** empties the pages, with a few seconds to undo.
- **Send a file:** stores any file up to 25 MB as it is. On a computer you can also drop files anywhere else on the page.
- **Files:** everything you’ve stored, the same on every device. **Open**, **Download** (on a phone, **Save**) and **Add to PDF**. The **✕** in a file’s corner deletes it straight away, with a few seconds to undo.
- Photos can be JPEG, PNG, WebP, GIF, BMP or AVIF. iPhone photos (HEIC) are converted automatically when you pick them on your iPhone. Pages from PDFs are copied across exactly, so their text stays sharp.

## Good to know

- **Deleted files and history:** GitHub keeps old versions of deleted files in the repository’s history. To remove them for good and keep the repository small, tap **Settings › Erase deleted files from the history**. It keeps everything you can see in the list.
- **Space:** GitHub suggests keeping a repository under 1 GB. A typical scanned page is 100 to 500 KB, so that’s thousands of pages. Erasing the history now and then frees the space taken by deleted files.
- **Your phone’s storage:** stored files live on GitHub, not your phone. The phone only keeps pages for a PDF you haven’t made yet. Opening a file doesn’t keep a copy unless you choose to save it.
- **Internet:** saving, sending and opening files need a connection. The app itself opens offline, and once you’ve made one PDF it can build them offline too.
- **The PDF tools:** merging uses two free, open-source libraries included with the app: pdf-lib (MIT licence) and Mozilla’s pdf.js (Apache 2.0 licence). Their licence files come with it.
- **Privacy:** the repository is private, so only you can see the files. Anyone with your token could read them too, so keep it to yourself.

## Phone and PC, both ways
- **Links and text**: type or paste into **Link or text** and tap **Send**. It appears under **Links and text** on your other devices: tap a link to open it, tap text to copy it.
- **Without opening Scan**: Settings › Shortcuts has the iPhone shortcuts (Send to PC, Send link to PC, From PC), a **Send to phone** bookmark button for your browser, and a Windows installer that adds **Send to › Phone** to the right-click menu, plus **Send clipboard to phone** (Ctrl+Alt+P) and **From phone** (Ctrl+Alt+O).
- Links and text are stored as comments on a private issue called **Scan inbox** in your files repository, so your token needs **Issues: Read and write** as well as Contents. Settings › Shortcuts walks you through it.

## Updating your apps
Open **Settings › Update your apps** (or `update.html`). Connect once with a token that can write to your iq, scan and FlashCards repositories. Then pick the app, choose the zip, and tap **Update**: only new or changed files are sent, in one go. It checks the zip belongs to that app first.
- Includes JSZip 3.10.1 (MIT licence).

## Reading without internet
- **Open** shows PDFs, photos and text files inside Scan, with zoom, and remembers the page you were on.
- Tap the arrow next to a file to **keep it offline**: a copy stays on this device (and is updated if the file changes), so it opens with no signal. Kept files say **· offline**. Settings shows the space they use and can remove them.

## Storage
Settings › Storage shows how big `scannerdata` is, against GitHub's recommended 1 GB. Deleted files still count,
because GitHub keeps every version. When the bar turns red (800 MB), start a fresh repository on your PC:
1. Open `scannerdata` › green **Code** button › **Download ZIP**, then unzip it (this has only your current files).
2. `scannerdata` › **Settings** › rename it `scannerdata-old`.
3. **+ › New repository** › name it `scannerdata` › **Private** › **Create repository**.
4. **Issues › New issue**, title it `Scan inbox` and submit (it must be issue number 1, so your shortcuts keep working).
5. **Add file › Upload files** › drag in the `files` folder (and `notes`, if there is one) from the download › **Commit changes**. Up to 100 files at a time.
6. GitHub **Settings › Developer settings › Fine-grained tokens** › your Scan token › **Edit** › add the new `scannerdata` › **Save**.
7. Open Scan and tap **Refresh** to check your files are there.
8. `scannerdata-old` › **Settings** › **Delete this repository**. This is what frees the space. (Links and text stay with the old one, so copy any you need first.)
