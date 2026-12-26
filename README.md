# Ref-lite

Ref-lite is a simple reference manager that opens directly in Microsoft Edge—nothing to install, no account required, and it works offline. Use it to keep your papers, reading notes, and PDFs organized in one place, and send formatted citations to **Microsoft Word** or **IDE-lite**.

![Ref-lite main screen showing collections, reference list, and details panel](screenshots/overview.png)

---

## Getting Started

1. Download these three files and put them in the same folder on your computer:
   - `index.html`
   - `app.js`
   - `app.css`
2. Double-click **`index.html`** to open Ref-lite in **Microsoft Edge**.
3. Type your name when prompted (this is only used to label notes and edits in shared libraries) and click **Continue**.
4. Choose a folder for your library (see the next section), or click **Continue in Scratch Mode** if you just want to try it out first.

> **Tip:** Bookmark the open Ref-lite tab in Edge so you can reopen it with one click.

---

## Set Up a Local or Shared Network Library

When you first open Ref-lite, you'll see the **Connect Your Library Folder** window:

![Connect Your Library Folder dialog](screenshots/connect-library.png)

### Option A: Personal Library (just for you)
1. Create an empty folder somewhere easy to find (for example, `Documents\My References`).
2. Click **Choose / Create Library Folder** in Ref-lite and pick that folder.
3. If Edge asks whether Ref-lite can view and edit files in the folder, click **Allow** / **Save changes**.

Ref-lite automatically saves all of your references, notes, and PDFs inside that folder.

### Option B: Shared Team / Network Library
You can keep a library on a shared work drive or network folder so your whole team sees the same papers:
1. Ask your team to create (or share) a folder on the network drive.
2. Open Ref-lite and click **Open Library Hub** in the top-left sidebar.
3. Under the **Libraries** tab, click **+ Shared** and select the shared folder.
4. Click **Refresh** whenever you want to check for papers teammates have added.
5. You can also add a **+ Personal** folder in the same Hub and switch between them—or use the **Copy / Move Entries** tab to copy papers from one library to another.

![Ref-lite Hub modal for managing Personal and Shared libraries](screenshots/hub-libraries.png)

> **Working away from the office?** Click **Take Offline** in the Hub to keep a local copy on your laptop and sync changes back when you reconnect.

---

## Everyday Basics

### Add a Reference
- **Quick Add (fastest):** Click **Quick Add** in the toolbar and paste a DOI (like `10.1038/...`), an arXiv ID, a PubMed ID, an ISBN, or a copied citation. If you pasted an ID, click **Look up online** to fill in the details automatically.
- **Drag and Drop a PDF:** Drop a PDF file anywhere onto Ref-lite to attach it to an existing paper or create a new reference from the paper's details.
- **Manual Entry:** Click **+ New Reference** to type in the details yourself.
- **Coming from another app?** Click **Migrate** to bring over references, collections, and PDFs from **Zotero**, **Mendeley**, **EndNote**, or **JabRef**.

![Quick Add Reference window](screenshots/quick-add.png)

### Organize & Find Papers
- **Collections:** Use the left sidebar to group papers by project, topic, or class.
- **Tags:** Add tags in the right-hand panel so you can quickly filter related papers later.
- **Smart Views:** Click **For Me**, **Unread**, **Reading**, **Starred**, **Missing PDF**, **Needs PDF**, **Incomplete Metadata**, or **Duplicates** to stay on top of your reading list.
- **Drag-and-Drop & Saved Searches:** Drag one or more selected rows directly onto a Collection, **Starred**, or **Reading** in the sidebar. Save active filters as **Personal** or **Shared** searches, and add optional 1-line descriptions to collections.
- **Search:** Type any word from a title, author, tag, note, or attached PDF in the search bar at the top. Tags are automatically normalized to lowercase hyphenated form (e.g., `machine-learning`).

---

## Export References to Microsoft Word

You can send selected references directly into Microsoft Word's built-in **Manage Sources** tool:

1. Check the boxes on the left side of the references you want to export.
2. In the action bar that appears above the list, click **Export for Word**.
   ![Selection bar with Export for Word button](screenshots/word-export.png)
3. A standard **Save As** window opens. Name your file (for example, `report-sources.xml`), choose where to put it, and click **Save**.
4. Open **Microsoft Word** and go to **References → Manage Sources → Browse…**
5. Select the file you just saved—your references are now ready to cite in Word.

---

## Helpful Extras

- **Color Themes:** Click the profile icon in the top-right corner to switch between light and dark color schemes.
- **Quick Menu (`Ctrl+K`) & Paper Links:** Press `Ctrl+K` anytime to search all actions or type `ref:<citekey>` to jump straight to a paper. Click **Copy Link** on any reference to share a `ref:<citekey>` link (or open `index.html#ref=<citekey>`).
- **Keyboard Triage (`?`):** Select a row and press `s` (star), `r` (cycle Unread → Reading → Read), `Space` (check), or `?` for the full shortcut cheat sheet.
- **Copy Citations (`Ctrl+Shift+C`):** Select one or more papers and press `Ctrl+Shift+C` to copy citations, or use the **In-Text** button in **Details** for inline APA/Chicago/MLA/IEEE/Vancouver citations.
- **PDF Reading, Notes & Reading Lists:** Open **Notes** to insert templates, toggle **Edit / Preview**, pull **PDF Markup Pins** into notes, or switch between **Shared Lab Summary** and **My Note**. Export clean Markdown or printable HTML reading lists from **Export → Share Bundle**.
- **Shared Lab Collaboration:** Each teammate's reading status, stars, endorsements (`👍`), comments (with `@mentions` and **Recommend to**), and personal notes are saved in separate conflict-free files on shared folders. Check **What's New** for recent lab activity, resolve concurrent metadata edits side by side, restore deleted papers from **Hub → Trash**, and configure canonical tags and lab health rules in **Hub** / **Health Check**.

---

## Keeping Ref-lite Up to Date

When you are online, Ref-lite quietly checks for newer versions without changing anything automatically:

- If a newer version is available, an **Update available** button appears in the top bar (you can also check manually from the **Profile menu → Check for Updates**).
- Click it, choose the folder where you saved `index.html`, and Ref-lite updates the app for you—then click **Reload Now** when you're ready.
- Your references, notes, and PDFs stay untouched in your library folder.
