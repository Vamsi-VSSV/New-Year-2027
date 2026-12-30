HAPPY NEW YEAR MY DEAR PANDU - SETUP GUIDE (OPTION B)
======================================================

Step 1: Unzip this folder
  Extract "new-year-pandu.zip" to your Desktop or any easy-to-find folder.

Step 2: Add your song and photos
  Inside the "new-year-pandu" folder (right next to index.html), copy:
  - Your song file, renamed to: song.mp3
  - Your photos, renamed to: photo1.jpg, photo2.jpg, photo3.jpg

Step 3: Edit your letter & captions
  Right-click "index.html" -> Open with Notepad (Windows) or TextEdit/VS Code.
  Scroll to the bottom <script> section and find:
    const SITE_DATA = { ... }
  Update:
  - songTitle
  - photos (add or remove rows as needed)
  - letterGreeting, letterBody, letterSignature
  Save the file (Ctrl+S / Cmd+S).

Step 4: Test locally
  Double-click "index.html" to open it in your browser and check all 5 pages.

Step 5: Publish online for free
  1. Go to https://app.netlify.com/drop
  2. Drag and drop the entire "new-year-pandu" folder into the page.
  3. Copy the live link Netlify gives you and share it with Pandu!
