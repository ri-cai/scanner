# Scan

An all-in-one scanner, PDF maker and file transfer for your phone and computer. Turn photos into PDFs, merge PDFs and photos in any page order, and send any file between your devices. Everything is stored in a private GitHub repository of yours, not on your phone, and you can open, download or delete it from either device.

## Set it up

You already know the routine from Flashcards. It takes about 5 minutes, and is easiest on a computer.

### 1. Put the app online
1. On GitHub, click **+ › New repository**. Name it `scan`, choose **Public**, and click **Create repository**.
2. Click **uploading an existing file**, drag in all 13 files from this folder (the app, its two PDF tools and their licences, and the icons), and click **Commit changes**.
3. Go to **Settings › Pages**. Under **Build and deployment**, set **Source** to **Deploy from a branch**, choose **main** and **/(root)**, and click **Save**.
4. After a minute or two the app is at `https://yourname.github.io/scan/`. On your iPhone, open it in Safari or Edge and tap **Share › Add to Home Screen**.

### 2. Make a private repository for your files
Click **+ › New repository**. Name it `scan-files`, choose **Private**, tick **Add a README file**, and click **Create repository**.

### 3. Let your token open it
You can reuse your Flashcards token, which stays exactly the same:
1. Click your profile picture, then **Settings › Developer settings › Personal access tokens › Fine-grained tokens**, and click your Flashcards token.
2. Click **Edit**. Under **Repository access**, add `scan-files` next to `flashcards-data`, then save.

(Or make a new token the same way as before: only `scan-files`, with **Contents: Read and write**.)

### 4. Connect your phone and computer
Open the app on each device, type `yourname/scan-files`, paste the token, and tap **Connect**.

## Using it

### Make a PDF
- **Add pages:** on your phone, tap **Take photo** for each page or **Choose photos** from your library. On a computer, use **Add photos** or drop photos on **Make a PDF**. Photos can be JPEG, PNG, WebP, GIF, BMP or AVIF. iPhone photos (HEIC) are converted automatically when you pick them on your iPhone.
- **Merge PDFs:** **Add a PDF** adds every page of a PDF from your device. In **Files**, **Add to PDF** does the same for a PDF or photo you’ve already stored. You can mix PDFs and photos freely.
- **Put the pages in order:** each page is a numbered tile. **‹** and **›** move it one place, tapping its number moves it to any position, **↻** rotates it and **✕** removes it. **Reverse the order** flips the whole lot. Each tile says where it came from, like “p3, Lecture notes”.
- **Finish:** give it a name, tick **Document look for photos** if you want crisp black-and-white paper, and tap **Make PDF and save**. Pages from PDFs are copied across exactly, so their text stays sharp and selectable. Photos go on A4 pages.

### Send and store files
- **Send a file as it is** stores anything up to 25 MB without changing it. On a computer you can also drop files anywhere outside **Make a PDF**.
- **Files** lists everything you’ve stored, the same on every device: **Open**, **Download** (on a phone, **Save or share**), **Add to PDF** and **Delete**.
- **Pages wait for you:** if you close the app or lose signal, the pages for an unsent PDF stay on that device until you make the PDF or tap **Start again**.

## Good to know

- **Deleted files and history:** GitHub keeps old versions of deleted files in the repository’s history. To remove them for good and keep the repository small, tap **Settings › Erase deleted files from the history**. It keeps everything you can see in the list.
- **Space:** GitHub suggests keeping a repository under 1 GB. A typical scanned page is 100 to 500 KB, so that’s thousands of pages. Erasing the history now and then frees the space taken by deleted files.
- **Your phone’s storage:** stored files live on GitHub, not your phone. The phone only keeps pages for a PDF you haven’t made yet. Opening a file doesn’t keep a copy unless you choose to save it.
- **Internet:** saving, sending and opening files need a connection. The app itself opens offline, and once you’ve made one PDF it can build them offline too.
- **The PDF tools:** merging uses two free, open-source libraries included with the app: pdf-lib (MIT licence) and Mozilla’s pdf.js (Apache 2.0 licence). Their licence files come with it.
- **Privacy:** the repository is private, so only you can see the files. Anyone with your token could read them too, so keep it to yourself.
